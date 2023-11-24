Welcome to the html wiki!

from flask import Flask, render_template, request
from flask_sqlalchemy import SQLAlchemy

app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///advising.db'
db = SQLAlchemy(app)

class Query(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    user_query = db.Column(db.String(255), nullable=False)

@app.route('/')
def index():
    return render_template('index.html')

@app.route('/process_query', methods=['POST'])
def process_query():
    if request.method == 'POST':
        user_query = request.form['query']
        save_query(user_query)
        advice = get_advice(user_query)
        return render_template('result.html', advice=advice)

def save_query(user_query):
    new_query = Query(user_query=user_query)
    db.session.add(new_query)
    db.session.commit()

def get_advice(user_query):
    # Add your advising logic here based on the user's query
    # This is just a placeholder example
    return f"Here's some advice for '{user_query}': This is a sample advice."

if __name__ == '__main__':
    db.create_all()
    app.run(debug=True)
