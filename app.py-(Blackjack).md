from flask import Flask, render_template, request, redirect, url_for, flash, jsonify
from flask_login import LoginManager, login_user, logout_user, login_required, current_user
from models import db, User, Apuesta, Estadistica
import random
import os
from datetime import datetime

app = Flask(__name__)

# Configuración para producción
app.config['SECRET_KEY'] = os.environ.get('SECRET_KEY', 'clave-secreta-para-desarrollo')

# Base de datos
base_dir = os.path.abspath(os.path.dirname(__file__))
db_path = os.path.join(base_dir, 'casino.db')
app.config['SQLALCHEMY_DATABASE_URI'] = f'sqlite:///{db_path}'
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False

db.init_app(app)
login_manager = LoginManager()
login_manager.init_app(app)
login_manager.login_view = 'login'

@login_manager.user_loader
def load_user(user_id):
    return User.query.get(int(user_id))

@app.route('/')
def index():
    return render_template('index.html')

@app.route('/register', methods=['GET', 'POST'])
def register():
    if request.method == 'POST':
        username = request.form['username']
        email = request.form['email']
        password = request.form['password']
        
        if User.query.filter_by(username=username).first():
            flash('El nombre de usuario ya existe')
            return redirect(url_for('register'))
        
        if User.query.filter_by(email=email).first():
            flash('El email ya está registrado')
            return redirect(url_for('register'))
        
        user = User(username=username, email=email)
        user.set_password(password)
        db.session.add(user)
        db.session.commit()
        
        # CREAR ESTADÍSTICAS PARA LOS 5 JUEGOS
        for juego in ['blackjack', 'poker', 'coinflip', 'tragaperras', 'caballos']:
            estadistica = Estadistica(user_id=user.id, juego=juego)
            db.session.add(estadistica)
        db.session.commit()
        
        flash('Registro exitoso. Ahora puedes iniciar sesión.')
        return redirect(url_for('login'))
    
    return render_template('register.html')

@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        username = request.form['username']
        password = request.form['password']
        user = User.query.filter_by(username=username).first()
        
        if user and user.check_password(password):
            login_user(user)
            return redirect(url_for('dashboard'))
        else:
            flash('Usuario o contraseña incorrectos')
    
    return render_template('login.html')

@app.route('/logout')
@login_required
def logout():
    logout_user()
    return redirect(url_for('index'))

@app.route('/dashboard')
@login_required
def dashboard():
    return render_template('dashboard.html', user=current_user)

@app.route('/blackjack')
@login_required
def blackjack():
    return render_template('blackjack.html')

@app.route('/poker')
@login_required
def poker():
    return render_template('poker.html')

@app.route('/coinflip')
@login_required
def coinflip():
    return render_template('coinflip.html')

# API BLACKJACK - ACEPTA GANANCIA PERSONALIZADA
@app.route('/api/blackjack/apostar', methods=['POST'])
@login_required
def blackjack_apostar():
    data = request.get_json()
    cantidad = float(data['cantidad'])
    
    if cantidad > current_user.balance:
        return jsonify({'error': 'Fondos insuficientes'}), 400
    
    # Aceptar resultado y ganancia personalizados del frontend
    resultado = data.get('resultado', random.choice(['ganada', 'perdida', 'empate']))
    ganancia = float(data.get('ganancia', 0))
    
    # Si no se proporciona ganancia, calcularla automáticamente
    if ganancia == 0:
        if resultado == 'ganada':
            ganancia = cantidad * 2
        elif resultado == 'empate':
            ganancia = cantidad
        # Si es 'perdida', ganancia permanece en 0
    
    current_user.balance = current_user.balance - cantidad + ganancia
    
    apuesta = Apuesta(
        user_id=current_user.id,
        juego='blackjack',
        cantidad=cantidad,
        resultado=resultado,
        ganancia=ganancia
    )
    
    stats = Estadistica.query.filter_by(user_id=current_user.id, juego='blackjack').first()
    stats.partidas_jugadas += 1
    if resultado == 'ganada':
        stats.partidas_ganadas += 1
    stats.ganancia_total += ganancia - cantidad
    stats.apuesta_total += cantidad
    
    db.session.add(apuesta)
    db.session.commit()
    
    return jsonify({
        'resultado': resultado,
        'ganancia': ganancia,
        'nuevo_balance': current_user.balance
    })

# API COINFLIP - MANTIENE LÓGICA ORIGINAL
@app.route('/api/coinflip/apostar', methods=['POST'])
@login_required
def coinflip_apostar():
    data = request.get_json()
    cantidad = float(data['cantidad'])
    eleccion = data['eleccion']
    
    if cantidad > current_user.balance:
        return jsonify({'error': 'Fondos insuficientes'}), 400
    
    resultado_moneda = random.choice(['cara', 'cruz'])
    resultado = 'ganada' if eleccion == resultado_moneda else 'perdida'
    ganancia = cantidad * 2 if resultado == 'ganada' else 0
    
    current_user.balance = current_user.balance - cantidad + ganancia
    
    apuesta = Apuesta(
        user_id=current_user.id,
        juego='coinflip',
        cantidad=cantidad,
        resultado=resultado,
        ganancia=ganancia
    )
    
    stats = Estadistica.query.filter_by(user_id=current_user.id, juego='coinflip').first()
    stats.partidas_jugadas += 1
    if resultado == 'ganada':
        stats.partidas_ganadas += 1
    stats.ganancia_total += ganancia - cantidad
    stats.apuesta_total += cantidad
    
    db.session.add(apuesta)
    db.session.commit()
    
    return jsonify({
        'resultado': resultado,
        'ganancia': ganancia,
        'nuevo_balance': current_user.balance,
        'resultado_moneda': resultado_moneda
    })

# API RULETA
@bp.route('/state', methods=['GET'])
@login_required
def get_state():
    """Obtiene el estado actual de la ruleta del usuario"""
    try:
        stats = Estadistica.query.filter_by(user_id=current_user.id, juego="ruleta").first()
        if not stats:
            stats = Estadistica(
                user_id=current_user.id,
                juego="ruleta",
                partidas_jugadas=0,
                partidas_ganadas=0,
                ganancia_total=0.0,
                apuesta_total=0.0
            )
            db.session.add(stats)
            db.session.commit()

        return jsonify({
            'ok': True,
            'balance': int(current_user.balance * 100),
            'stats': {
                'partidas_jugadas': stats.partidas_jugadas,
                'partidas_ganadas': stats.partidas_ganadas,
                'ganancia_total': stats.ganancia_total,
                'apuesta_total': stats.apuesta_total
            }
        })
    except Exception as e:
        return jsonify({'error': f'Error obteniendo estado: {str(e)}'}), 400


@bp.route('/place', methods=['POST'])
@login_required
def place_bets():
    """Coloca las apuestas y descuenta el dinero del balance"""
    try:
        data = request.get_json()
        bets = data.get('bets', [])
        min_cell = data.get('min_cell', 20)

        if not bets:
            return jsonify({'error': 'No hay apuestas para procesar'}), 400

        total_bet_cents = sum(bet['amount'] for bet in bets)
        total_bet_euros = total_bet_cents / 100

        for bet in bets:
            if bet['amount'] < min_cell:
                return jsonify({'error': f'Apuesta mínima por casilla: {min_cell}¢'}), 400

        if total_bet_euros > current_user.balance:
            return jsonify({'error': 'Fondos insuficientes'}), 400

        current_user.balance -= total_bet_euros

        apuesta = Apuesta(
            user_id=current_user.id,
            juego='ruleta',
            cantidad=total_bet_euros,
            ganancia=0,
            resultado='PENDIENTE'
        )
        db.session.add(apuesta)
        db.session.commit()

        return jsonify({
            'ok': True,
            'balance': int(current_user.balance * 100),
            'mensaje': f'Apuestas colocadas: {total_bet_euros:.2f}€'
        })
    except Exception as e:
        db.session.rollback()
        return jsonify({'error': f'Error colocando apuestas: {str(e)}'}), 400


@bp.route('/spin', methods=['POST'])
@login_required
def spin_ruleta():
    """Realiza un giro de ruleta y actualiza estadísticas"""
    try:
        data = request.get_json()
        bets = data.get('bets', [])
        result_number = data.get('result', 0)

        if not bets:
            return jsonify({'error': 'No hay apuestas para liquidar'}), 400

        PAYOUT = {
            'straight': 35, 'split': 17, 'street': 11,
            'corner': 8, 'line': 5, 'dozen': 2, 'column': 2, 'even': 1
        }

        REDS = {1,3,5,7,9,12,14,16,18,19,21,23,25,27,30,32,34,36}

        total_bet_cents = sum(bet['amount'] for bet in bets)
        total_win_cents = 0
        total_returned_cents = 0

        # Calcular resultado
        for bet in bets:
            tipo = bet['type']
            cantidad = bet['amount']
            numeros = set(bet['set'])
            label = bet.get('label', '').lower()

            gana = False
            if tipo == 'even':
                if ('rojo' in label and result_number in REDS) \
                or ('negro' in label and result_number not in REDS and result_number != 0) \
                or ('par' in label and result_number % 2 == 0 and result_number != 0) \
                or ('impar' in label and result_number % 2 == 1) \
                or ('1-18' in label and 1 <= result_number <= 18) \
                or ('19-36' in label and 19 <= result_number <= 36):
                    gana = True
            elif result_number in numeros:
                gana = True

            if gana:
                total_win_cents += cantidad * PAYOUT.get(tipo, 0)
                total_returned_cents += cantidad

        # Conversión a euros
        total_bet_euros = total_bet_cents / 100
        total_win_euros = total_win_cents / 100
        total_returned_euros = total_returned_cents / 100
        total_neto = total_win_euros + total_returned_euros - total_bet_euros

        # Actualizar balance del usuario
        current_user.balance += total_neto

        # Actualizar estadísticas globales
        stats = Estadistica.query.filter_by(user_id=current_user.id, juego="ruleta").first()
        if not stats:
            stats = Estadistica(
                user_id=current_user.id,
                juego="ruleta",
                partidas_jugadas=0,
                partidas_ganadas=0,
                ganancia_total=0.0,
                apuesta_total=0.0
            )
            db.session.add(stats)

        stats.partidas_jugadas += 1
        stats.apuesta_total += total_bet_euros
        #  ganancia_total debe sumar ganancia bruta
        stats.ganancia_total += total_win_euros
        
        if total_win_euros > 0:
            stats.partidas_ganadas += 1

        # Actualizar apuesta
        apuesta = Apuesta.query.filter_by(
            user_id=current_user.id, juego='ruleta', resultado='PENDIENTE'
        ).order_by(Apuesta.id.desc()).first()

        if apuesta:
            apuesta.ganancia = total_win_euros
            apuesta.resultado = f'Número {result_number} - Ganancia: {total_win_euros:.2f}€'

        db.session.commit()

        return jsonify({
            'ok': True,
            'balance': int(current_user.balance * 100),
            'stats': {
                'partidas_jugadas': stats.partidas_jugadas,
                'partidas_ganadas': stats.partidas_ganadas,
                'ganancia_total': stats.ganancia_total,
                'apuesta_total': stats.apuesta_total
            },
            'result': result_number,
            'mensaje': f'¡Sale el número {result_number}! Ganancia: {total_win_euros:.2f}€'
        })
    except Exception as e:
        db.session.rollback()
        return jsonify({'error': f'Error en el giro: {str(e)}'}), 400

# API POKER - ACEPTA GANANCIA PERSONALIZADA
@app.route('/api/poker/apostar', methods=['POST'])
@login_required
def poker_apostar():
    data = request.get_json()
    cantidad = float(data['cantidad'])
    
    if cantidad > current_user.balance:
        return jsonify({'error': 'Fondos insuficientes'}), 400
    
    # Aceptar resultado y ganancia personalizados del frontend
    resultado = data.get('resultado', random.choice(['ganada', 'perdida', 'empate']))
    ganancia = float(data.get('ganancia', 0))
    
    # Si no se proporciona ganancia, calcularla automáticamente
    if ganancia == 0:
        if resultado == 'ganada':
            ganancia = cantidad * 3
        elif resultado == 'empate':
            ganancia = cantidad
        # Si es 'perdida', ganancia permanece en 0
    
    current_user.balance = current_user.balance - cantidad + ganancia
    
    apuesta = Apuesta(
        user_id=current_user.id,
        juego='poker',
        cantidad=cantidad,
        resultado=resultado,
        ganancia=ganancia
    )
    
    stats = Estadistica.query.filter_by(user_id=current_user.id, juego='poker').first()
    stats.partidas_jugadas += 1
    if resultado == 'ganada':
        stats.partidas_ganadas += 1
    stats.ganancia_total += ganancia - cantidad
    stats.apuesta_total += cantidad
    
    db.session.add(apuesta)
    db.session.commit()
    
    return jsonify({
        'resultado': resultado,
        'ganancia': ganancia,
        'nuevo_balance': current_user.balance
    })

# NUEVAS RUTAS PARA TRAGAPERRAS Y CARRERA DE CABALLOS
@app.route('/tragaperras')
@login_required
def tragaperras():
    return render_template('tragaperras.html')

@app.route('/caballos')
@login_required
def caballos():
    return render_template('caballos.html')

# API TRAGAPERRAS
@app.route('/api/tragaperras/apostar', methods=['POST'])
@login_required
def tragaperras_apostar():
    data = request.get_json()
    cantidad = float(data['cantidad'])
    
    if cantidad > current_user.balance:
        return jsonify({'error': 'Fondos insuficientes'}), 400
    
    # Aceptar resultado y ganancia personalizados del frontend
    resultado = data.get('resultado', 'perdida')
    ganancia = float(data.get('ganancia', 0))
    
    current_user.balance = current_user.balance - cantidad + ganancia
    
    apuesta = Apuesta(
        user_id=current_user.id,
        juego='tragaperras',
        cantidad=cantidad,
        resultado=resultado,
        ganancia=ganancia
    )
    
    stats = Estadistica.query.filter_by(user_id=current_user.id, juego='tragaperras').first()
    if not stats:
        stats = Estadistica(user_id=current_user.id, juego='tragaperras')
        db.session.add(stats)
    
    stats.partidas_jugadas += 1
    if resultado == 'ganada':
        stats.partidas_ganadas += 1
    stats.ganancia_total += ganancia - cantidad
    stats.apuesta_total += cantidad
    
    db.session.add(apuesta)
    db.session.commit()
    
    return jsonify({
        'resultado': resultado,
        'ganancia': ganancia,
        'nuevo_balance': current_user.balance
    })

# API CARRERA DE CABALLOS
@app.route('/api/caballos/apostar', methods=['POST'])
@login_required
def caballos_apostar():
    data = request.get_json()
    cantidad = float(data['cantidad'])
    
    if cantidad > current_user.balance:
        return jsonify({'error': 'Fondos insuficientes'}), 400
    
    # Aceptar resultado y ganancia personalizados del frontend
    resultado = data.get('resultado', 'perdida')
    ganancia = float(data.get('ganancia', 0))
    
    current_user.balance = current_user.balance - cantidad + ganancia
    
    apuesta = Apuesta(
        user_id=current_user.id,
        juego='caballos',
        cantidad=cantidad,
        resultado=resultado,
        ganancia=ganancia
    )
    
    stats = Estadistica.query.filter_by(user_id=current_user.id, juego='caballos').first()
    if not stats:
        stats = Estadistica(user_id=current_user.id, juego='caballos')
        db.session.add(stats)
    
    stats.partidas_jugadas += 1
    if resultado == 'ganada':
        stats.partidas_ganadas += 1
    stats.ganancia_total += ganancia - cantidad
    stats.apuesta_total += cantidad
    
    db.session.add(apuesta)
    db.session.commit()
    
    return jsonify({
        'resultado': resultado,
        'ganancia': ganancia,
        'nuevo_balance': current_user.balance
    })

@app.route('/estadisticas')
@login_required
def estadisticas():
    stats = Estadistica.query.filter_by(user_id=current_user.id).all()
    apuestas_recientes = Apuesta.query.filter_by(user_id=current_user.id).order_by(Apuesta.fecha.desc()).limit(10).all()
    
    return render_template('estadisticas.html', 
                         stats=stats, 
                         apuestas=apuestas_recientes,
                         user=current_user)

# RUTAS PARA PERFIL Y FONDOS
@app.route('/perfil', methods=['GET', 'POST'])
@login_required
def perfil():
    if request.method == 'POST':
        nuevo_username = request.form.get('username')
        nuevo_email = request.form.get('email')
        nueva_password = request.form.get('password')
        
        if nuevo_username and nuevo_username != current_user.username:
            usuario_existente = User.query.filter_by(username=nuevo_username).first()
            if usuario_existente:
                flash('El nombre de usuario ya está en uso')
                return redirect(url_for('perfil'))
            current_user.username = nuevo_username
        
        if nuevo_email and nuevo_email != current_user.email:
            email_existente = User.query.filter_by(email=nuevo_email).first()
            if email_existente:
                flash('El email ya está en uso')
                return redirect(url_for('perfil'))
            current_user.email = nuevo_email
        
        if nueva_password:
            if len(nueva_password) < 6:
                flash('La contraseña debe tener al menos 6 caracteres')
                return redirect(url_for('perfil'))
            current_user.set_password(nueva_password)
        
        db.session.commit()
        flash('Perfil actualizado correctamente')
        return redirect(url_for('perfil'))
    
    return render_template('perfil.html', user=current_user)

@app.route('/api/agregar_fondos', methods=['POST'])
@login_required
def agregar_fondos():
    data = request.get_json()
    cantidad = float(data['cantidad'])
    
    if cantidad <= 0:
        return jsonify({'error': 'La cantidad debe ser mayor a 0'}), 400
    
    current_user.balance += cantidad
    db.session.commit()
    
    return jsonify({
        'nuevo_balance': current_user.balance,
        'mensaje': f'Se agregaron ${cantidad:.2f} a tu cuenta'
    })

# API: obtener saldo actual del usuario
@app.route('/api/balance', methods=['GET'])
@login_required
def api_balance():
    return jsonify({'balance': current_user.balance})

# Ruta de debug para ver la base de datos
@app.route('/debug/db')
def debug_db():
    import sqlite3
    conn = sqlite3.connect('casino.db')
    cursor = conn.cursor()
    
    resultado = "<h1>Debug Base de Datos</h1>"
    
    # Obtener tablas
    cursor.execute("SELECT name FROM sqlite_master WHERE type='table';")
    tablas = cursor.fetchall()
    
    for tabla in tablas:
        nombre_tabla = tabla[0]
        resultado += f"<h2>Tabla: {nombre_tabla}</h2>"
        
        cursor.execute(f"SELECT * FROM {nombre_tabla}")
        filas = cursor.fetchall()
        
        if filas:
            # Obtener nombres de columnas
            cursor.execute(f"PRAGMA table_info({nombre_tabla})")
            columnas = [col[1] for col in cursor.fetchall()]
            
            resultado += "<table border='1'><tr>"
            for columna in columnas:
                resultado += f"<th>{columna}</th>"
            resultado += "</tr>"
            
            for fila in filas:
                resultado += "<tr>"
                for valor in fila:
                    resultado += f"<td>{valor}</td>"
                resultado += "</tr>"
            resultado += "</table>"
        else:
            resultado += "<p>No hay datos</p>"
    
    conn.close()
    return resultado

if __name__ == '__main__':
    with app.app_context():
        db.create_all()
    app.run(debug=True)

