# Happy---Birthday--mukhlisah 
<div id="lockScreen">
    <div class="lock-box">
        <h1>🔒 For Mukhlisah Only</h1>
        <p>This little surprise is only for you 💙</p>

        <input type="password" id="passwordInput" placeholder="Enter password">
        <button onclick="unlock()">Open 💌</button>

        <p id="error"></p>
    </div>
</div>#lockScreen {
    position: fixed;
    width: 100%;
    height: 100%;
    background: linear-gradient(135deg, #001f5b, #0077ff);
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 9999;
}
<script>
function unlock() {

    let password = document.getElementById("passwordInput").value;

    // Change this password to your own
    if(password === "Mukhlisah") {

        document.getElementById("lockScreen").style.display = "none";

    } else {

        document.getElementById("error").innerHTML =
        "Wrong password 💔 Try again";
    }
}
</script>
.lock-box {
    background: white;
    padding: 35px;
    border-radius: 25px;
    text-align: center;
    width: 300px;
    box-shadow: 0 0 30px rgba(0,0,0,0.3);
}

.lock-box h1 {
    color: #004aad;
}

.lock-box input {
    width: 90%;
    padding: 12px;
    border-radius: 20px;
    border: 1px solid #aaa;
    margin: 15px 0;
}

.lock-box button {
    background: #004aad;
    color: white;
    border: none;
    padding: 12px 30px;
    border-radius: 20px;
    cursor: pointer;
}

#error {
    color: red;
    margin-top: 10px;
}
