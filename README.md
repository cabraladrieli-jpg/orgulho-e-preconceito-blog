# orgulho-e-preconceito-blog
📁 orgulho-e-preconceito-blog
   📄 index.html
   📄 style.css
   📄 script.js
   
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Georgia, serif;
    background-color: #f7f1e8;
    color: #40352d;
    line-height: 1.7;
    transition: 0.3s;
}

header {
    background-color: #514236;
    color: white;
    text-align: center;
    padding: 40px 20px;
}

header h1 {
    font-size: 36px;
}

button {
    margin-top: 20px;
    padding: 10px 18px;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    background-color: #d8b98c;
    color: #30251d;
}

nav {
    background-color: #e8d8c4;
    text-align: center;
    padding: 15px;
}

nav a {
    color: #40352d;
    text-decoration: none;
    margin: 0 12px;
}

main {
    max-width: 900px;
    margin: auto;
    padding: 25px;
}

section {
    margin: 35px 0;
}

h2 {
    color: #725c4c;
    margin-bottom: 15px;
}

.post {
    background-color: #fffaf3;
    padding: 22px;
    margin: 18px 0;
    border-radius: 10px;
    box-shadow: 0 3px 10px #00000015;
}

.post h3 {
    margin-bottom: 10px;
}

footer {
    background-color: #514236;
    color: white;
    text-align: center;
    padding: 25px;
}

/* Tema escuro */

body.escuro {
    background-color: #201d1b;
    color: #eee3d5;
}

body.escuro header,
body.escuro footer {
    background-color: #171412;
}

body.escuro nav {
    background-color: #38302a;
}

body.escuro nav a {
    color: #f4e8d8;
}

body.escuro h2 {
    color: #d8b98c;
}

body.escuro .post {
    background-color: #302923;
}

@media (max-width: 600px) {
    header h1 {
        font-size: 28px;
    }

    nav a {
        display: inline-block;
        margin: 5px;
    }

    main {
        padding: 15px;
    }
}

const botaoTema = document.getElementById("tema");

botaoTema.addEventListener("click", function() {
    document.body.classList.toggle("escuro");

    if (document.body.classList.contains("escuro")) {
        botaoTema.textContent = "☀️ Tema claro";
    } else {
        botaoTema.textContent = "🌙 Tema escuro";
    }
});

