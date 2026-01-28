# R-SE-BLACK.github.io
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>RØSE BLACK — Cult Streetwear</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;700;900&display=swap" rel="stylesheet">

    <style>
        :root {
            --black: #000;
            --white: #F2F2F2;
            --grey: #8C8C8C;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: var(--black);
            color: var(--white);
        }

        section {
            position: relative;
            width: 100%;
            min-height: 100vh;
            display: flex;
            align-items: center;
            padding: 10%;
        }

        .bg {
            position: absolute;
            inset: 0;
            background-size: cover;
            background-position: center;
            filter: brightness(0.45);
        }

        .content {
            position: relative;
            max-width: 700px;
            z-index: 2;
        }

        h1 {
            font-size: clamp(3rem, 6vw, 5rem);
            font-weight: 900;
            letter-spacing: -2px;
        }

        h2 {
            font-size: 2.2rem;
            font-weight: 700;
            margin-bottom: 1rem;
        }

        p {
            color: var(--grey);
            font-size: 1.1rem;
            margin-top: 1.5rem;
        }

        .center {
            text-align: center;
            justify-content: center;
        }

        .products {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .product {
            border: 1px solid #111;
            padding: 2rem;
            background: rgba(0,0,0,0.6);
        }

        footer {
            padding: 3rem;
            text-align: center;
            font-size: 0.8rem;
            color: var(--grey);
            border-top: 1px solid #111;
        }
    </style>
</head>
<body>

<!-- HERO -->
<section>
    <div class="bg" style="background-image:url('https://images.unsplash.com/photo-1520975916090-3105956dac38');"></div>
    <div class="content">
        <h1>RØSE BLACK</h1>
        <p>La luz no nace limpia.  
        Nace del golpe, del ruido y de la sombra.</p>
    </div>
</section>

<!-- MANIFESTO -->
<section class="center">
    <div class="bg" style="background-image:url('https://images.unsplash.com/photo-1503341455253-b2e723bb3dbb');"></div>
    <div class="content">
        <h2>MANIFIESTO</h2>
        <p>
            No brillamos desde el privilegio.  
            Brillamos desde el conflicto.
            <br><br>
            Es lujo porque sobrevivió.  
            No porque presume.
        </p>
    </div>
</section>

<!-- PRODUCT -->
<section>
    <div class="bg" style="background-image:url('https://images.unsplash.com/photo-1521334884684-d80222895322');"></div>
    <div class="content">
        <h2>PRODUCTO CLAVE</h2>

        <div class="products">
            <div class="product">
                <h3>Hoodies Heavyweight</h3>
                <p>420–500 gsm · Oversized · Presencia</p>
            </div>
            <div class="product">
                <h3>Boxy Tees</h3>
                <p>Algodón premium · Silueta dominante</p>
            </div>
            <div class="product">
                <h3>Joggers</h3>
                <p>Estructura · Costuras visibles</p>
            </div>
            <div class="product">
                <h3>Drops</h3>
                <p>Ediciones limitadas · No reposición</p>
            </div>
        </div>
    </div>
</section>

<!-- CTA -->
<section class="center">
    <div class="bg" style="background-image:url('https://images.unsplash.com/photo-1600180758890-6b94519a8ba6');"></div>
    <div class="content">
        <h2>NO ES MODA</h2>
        <p>Es uniforme para los que resisten.</p>
    </div>
</section>

<footer>
    © RØSE BLACK — Luxury Streetwear Counterculture
</footer>

</body>
</html>
