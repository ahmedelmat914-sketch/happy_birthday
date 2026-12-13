```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>A7MED | Creative World</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #080b14;
    color: white;
    overflow-x: hidden;
}

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 25px 8%;
    border-bottom: 1px solid #ffffff15;
}

.logo {
    font-size: 27px;
    font-weight: 900;
    color: #00e5ff;
    letter-spacing: 2px;
}

nav a {
    color: #aaa;
    text-decoration: none;
    margin-right: 20px;
    transition: .3s;
}

nav a:hover {
    color: #00e5ff;
}

.hero {
    min-height: 85vh;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 40px 20px;
    background:
    radial-gradient(circle at 50% 40%, #063b5540, transparent 50%);
}

.hero-content {
    max-width: 800px;
    animation: appear 1.2s ease;
}

.badge {
    display: inline-block;
    border: 1px solid #00e5ff;
    color: #00e5ff;
    padding: 10px 20px;
    border-radius: 30px;
    margin-bottom: 30px;
}

h1 {
    font-size: clamp(45px, 9vw, 90px);
    font-weight: 900;
    line-height: 1.2;
}

h1 span {
    color: #00e5ff;
    text-shadow: 0 0 30px #00e5ff70;
}

.hero p {
    color: #aaa;
    font-size: 18px;
    line-height: 2;
    margin: 25px 0;
}

.btn {
    display: inline-block;
    padding: 15px 35px;
    background: #00e5ff;
    color: #080b14;
    border-radius: 10px;
    text-decoration: none;
    font-weight: bold;
    transition: .3s;
}

.btn:hover {
    transform: translateY(-5px);
    box-shadow: 0 0 30px #00e5ff80;
}

section {
    padding: 80px 8%;
}

.section-title {
    text-align: center;
    font-size: 35px;
    margin-bottom: 45px;
}

.section-title span {
    color: #00e5ff;
}

.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 25px;
}

.card {
    background: #111827;
    border: 1px solid #ffffff12;
    border-radius: 18px;
    padding: 35px 25px;
    transition: .4s;
}

.card:hover {
    transform: translateY(-10px);
    border-color: #00e5ff;
    box-shadow: 0 10px 40px #00e5ff15;
}

.icon {
    font-size: 40px;
    margin-bottom: 20px;
}

.card h3 {
    margin-bottom: 15px;
    color: #00e5ff;
}

.card p {
    color: #aaa;
    line-height: 1.8;
}

.about {
    text-align: center;
    background: #0d1321;
}

.about p {
    max-width: 700px;
    margin: auto;
    color: #aaa;
    line-height: 2.2;
    font-size: 17px;
}

footer {
    padding: 30px;
    text-align: center;
    color: #777;
    border-top: 1px solid #ffffff15;
}

footer span {
    color: #00e5ff;
}

@keyframes appear {
    from {
        opacity: 0;
        transform: translateY(40px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@media(max-width:600px) {
    header {
        flex-direction: column;
        gap: 20px;
    }

    nav a {
        margin: 0 7px;
        font-size: 13px;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">A7MED.</div>

    <nav>
        <a href="#home">الرئيسية</a>
        <a href="#services">مهاراتي</a>
        <a href="#about">من أنا؟</a>
    </nav>
</header>

<main>

<section class="hero" id="home">
    <div class="hero-content">

        <div class="badge">WELCOME TO MY WORLD</div>

        <h1>
            THINK BIG.<br>
            <span>CREATE MORE.</span>
        </h1>

        <p>
            مرحباً بك في عالمي الإبداعي.
            هنا تتحول الأفكار إلى إبداعات،
            والطموحات إلى إنجازات.
        </p>

        <a href="#about" class="btn">اكتشف عالمي ↗</a>

    </div>
</section>

<section id="services">

    <h2 class="section-title">
        WHAT I <span>DO</span>
    </h2>

    <div class="cards">

        <div class="card">
            <div class="icon">🎨</div>
            <h3>Graphic Design</h3>
            <p>ابتكار تصاميم إبداعية وهوية بصرية مميزة.</p>
        </div>

        <div class="card">
            <div class="icon">⚽</div>
            <h3>Sports Design</h3>
            <p>تصميم بوسترات كرة القدم والإعلانات الرياضية.</p>
        </div>

        <div class="card">
            <div class="icon">💻</div>
            <h3>Web Development</h3>
            <p>إنشاء مواقع إلكترونية عصرية وتفاعلية.</p>
        </div>

    </div>

</section>

<section class="about" id="about">

    <h2 class="section-title">
        ABOUT <span>ME</span>
    </h2>

    <p>
        أنا أحمد محمد بركات أحمد،
        مصمم جرافيك رياضي ومهتم بعالم التكنولوجيا والبرمجة.
        أؤمن أن الإبداع لا حدود له،
        وأن كل مشروع جديد هو فرصة لصناعة شيء استثنائي.
    </p>

</section>

</main>

<footer>
    © 2026 <span>A7MED</span> — All Rights Reserved.
    <br><br>
    Designed with Creativity ⚡
</footer>

</body>
</html>
```
