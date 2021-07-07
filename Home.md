`<!DOCTYPE html>
<html lang="en" style="width: 100%; padding: 0px; margin: 0px">

<head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <style>
        * {
            box-sizing: border-box;
            /* apply this to help have a good layout*/
            font-family: sans-serif;
        }
        
        .nav-link {
            color: #fff;
            text-decoration: none;
            padding: 20px;
            /*remove the underline effect*/
        }
    </style>
</head>

<body style="width: 100%; padding: 20px; margin: 0px">
    <!-- Header -->
    <header style="border: solid 2px black; width: 100%; height: 100px;">
        Header Section
    </header>
    <!--/ Header -->

    <!-- middle section -->
    <div style="display: flex; width: 100%; margin-top: 10px;">
        <aside style="width: 29.5%; height: 420px; border: dashed black 2px;">
            content side zone
        </aside>
        <!-- Main section -->
        <main style="width: 69.5%; margin-left: 1%; padding: 10px; display: flex; border: solid 2px black;">

            <div style="width: 80%;  height: 400px; border: solid 2px red;">
                content
            </div>
            <div style="width: 20%; height: 400px; border: dashed 2px red;">
                right content
            </div>
        </main>
        <!-- Main section -->
    </div>
    <!--/ middle section -->

    <footer style="width: 100%; height: 100px; border: solid 1px black; margin: 10px;">
        Footer zone
    </footer>

</body>

</html>`