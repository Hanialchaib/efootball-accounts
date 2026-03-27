
<!DOCTYPE html>
<html>
<head>
    <title>جَمْع الحسابات - eFootball 2026</title>
</head>
<body>
    <h1>الحسابات النشطة:</h1>
    <ul id="accounts"></ul>

    <script>
        fetch("https://api.egamefootball2026.com/active-accounts")
            .then(response => response.json())
            .then(data => {
                const list = document.getElementById("accounts");
                data.forEach(account => {
                    const li = document.createElement("li");
                    li.textContent = `اسم: ${account.name}, عنوان: ${account.url}`;
                    list.appendChild(li);
                });
            })
            .catch(error => console.error("خطأ:", error));
    </script>
</body>
</html>
