# Kamran-brick-kiln
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kamran Brick Kiln</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    transition: 0.3s;
}

/* Dark Theme */
body.dark {
    background: #111;
    color: white;
}

/* Light Theme */
body.light {
    background: #f5f5f5;
    color: black;
}

header {
    display: flex;
    justify-content: space-between;
    padding: 15px;
    background: black;
    color: white;
}

.logo {
    font-size: 20px;
    font-weight: bold;
}

nav a {
    margin: 10px;
    color: white;
    text-decoration: none;
}

.section {
    padding: 20px;
}

img {
    width: 100%;
    border-radius: 10px;
    margin-top: 10px;
}

video {
    width: 100%;
    margin-top: 10px;
}

button {
    padding: 10px;
    margin-top: 10px;
    cursor: pointer;
}

/* Mobile Responsive */
@media (max-width: 600px) {
    header {
        flex-direction: column;
        align-items: center;
    }
}
</style>

</head>

<body class="dark">

<header>
    <div class="logo">Kamran Brick Kiln</div>
    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#blog">Notes/Blog</a>
        <a href="#contact">Contact</a>
    </nav>
    <button onclick="toggleTheme()">🌙/☀️</button>
</header>

<!-- HOME -->
<section id="home" class="section">
    <h2>Brick Manufacturing Process</h2>

    <img src="https://images.unsplash.com/photo-1581091215367-59ab6b1f16d0" alt="Bricks">
    <img src="https://images.unsplash.com/photo-1600585154340-be6161a56a0c" alt="Kiln">

    <video controls>
        <source src="https://www.w3schools.com/html/mov_bbb.mp4" type="video/mp4">
    </video>
</section>

<!-- ABOUT -->
<section id="about" class="section">
    <h2>About Us</h2>
    <div contenteditable="true" style="border:1px solid gray; padding:10px;">
        Write about your brick kiln here. You can edit this anytime.
    </div>
</section>

<!-- BLOG -->
<section id="blog" class="section">
    <h2>Notes / Blog</h2>
    <textarea id="blogInput" placeholder="Write something..." style="width:100%;height:100px;"></textarea>
    <button onclick="addPost()">Add Post</button>

    <div id="posts"></div>
</section>

<!-- CONTACT -->
<section id="contact" class="section">
    <h2>Contact Us</h2>
    <p>📞 8899559566</p>
    <p>📞 7006067002</p>
    <p>📧 ashaqhussainmalla777@gmail.com</p>
</section>

<script>
// Theme toggle
function toggleTheme() {
    document.body.classList.toggle("dark");
    document.body.classList.toggle("light");
}

// Blog system
function addPost() {
    let text = document.getElementById("blogInput").value;
    let post = document.createElement("p");
    post.innerText = text;
    document.getElementById("posts").appendChild(post);
    document.getElementById("blogInput").value = "";
}
</script>

</body>
</html>
