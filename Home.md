`/* Reset some basic styles */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    line-height: 1.6;
    background-color: #f4f4f4;
    color: #333;
}

/* Header Styles */
.header {
    background-color: #222;
    padding: 1rem;
    color: #fff;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.header .logo-img {
    width: 50px;
    height: auto;
}

.nav a {
    color: #fff;
    margin: 0 15px;
    text-decoration: none;
    font-weight: bold;
}

.nav a:hover {
    color: #ffcc00;
}

/* Hero Section */
.hero {
    background: url('path_to_your_banner_image.jpg') no-repeat center center/cover;
    height: 400px;
    display: flex;
    justify-content: center;
    align-items: center;
    color: #fff;
    text-align: center;
}

.hero h1 {
    font-size: 2.5rem;
    margin-bottom: 20px;
}

.hero .cta-button {
    padding: 10px 20px;
    background-color: #ffcc00;
    color: #333;
    text-decoration: none;
    font-weight: bold;
    border-radius: 5px;
}

.hero .cta-button:hover {
    background-color: #f4b400;
}

/* Section Styles */
section {
    padding: 40px 20px;
    text-align: center;
}

h2 {
    font-size: 2rem;
    margin-bottom: 20px;
}

.cta-button {
    padding: 10px 20px;
    background-color: #ffcc00;
    color: #333;
    text-decoration: none;
    font-weight: bold;
    border-radius: 5px;
}

.cta-button:hover {
    background-color: #f4b400;
}

/* Footer Styles */
.footer {
    background-color: #222;
    color: #fff;
    text-align: center;
    padding: 20px;
}

.footer .social-media a {
    color: #fff;
    margin: 0 15px;
    text-decoration: none;
}

.footer .social-media a:hover {
    color: #ffcc00;
}
