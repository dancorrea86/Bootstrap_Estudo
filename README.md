# Estudos Bootstrap

Esse é um repositório simples para estudos do bootstrap.

## Exercício número 1

Esse exercício foi para treinar um layout básico de SAAS, com uma barra de navegação em cima, o conteúdo no meio ocupando
todo o espaço disponível e um footer.

Eu resolvi esse problema utilizando o diplay flex, com uma estrutura.

Documentação bootstrap - [https://getbootstrap.com/docs/5.3/utilities/flex/#grow-and-shrink] 

```html
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet"
        integrity="sha384-sRIl4kxILFvY47J16cr9ZwB07vP4J8+LH7qKQnuqkuIAvNWLzeN8tE5YBujZqJLB" crossorigin="anonymous">
    <title>Document</title>
</head>
<div class="min-vh-100 d-flex flex-column bg-light">
    <nav class="bg-primary"></nav>
    <div class="flex-grow-1 align-items-center justify-content-center"></div>
    <footer class="bg-white">Footer<footer>
</div>
```

Na Div principal coloquei um "min-vh-100" para o conteúdo ocupar 100% da altura da página.
Também coloquei a classe "d-flex" para o conteiner ser diplay flex e coloquei o "flex-column" para a orientação ser em colunas.


Dentro dessa DIV principal tenho 3 itens:
- NAV
- DIV - coloquei a classe "flex-grow-1"
- FOOTER

## Exercício número 2

Neste exercício eu quero treinar um Layout básico de SAAS com uma sidebar.

Eu resolvi esse problema com Bootstrap Columns.

Documentação Bootstrap - [https://getbootstrap.com/docs/5.3/layout/columns/]

```html
<div class="min-vh-100 row bg-light">
    <nav class="col-1 bg-primary shadow-sm text-white p-3">
        <div class="d-flex flex-column gap-3">
            <a class="text-white" href="#">Home</a>
            <a class="text-white" href="#">About</a>
        </div>
    </nav>

    <div class="col-1">
        <button class="btn btn-primary">Click me</button>
    </div>

    <main class="col-10 align-items-center justify-content-center">
        <div>
            <h1>Hello, world!</h1>
        </div>
    </main>
</div>
```

A DIV principal eu utilizei a classe "row". E nos elementos filhos a classe "col- "
- NAV - "col-1"
- DIV = "col-1"
- MAIN - "col-10"