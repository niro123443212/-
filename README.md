
function run(command) {
  command = command.trim();

  if (!command) return;

  const status = document.getElementById("status");

  let search = command.match(
    /(?:ابحث عن|ابحث|بحث عن)\s*(.+)/i
  );

  if (search) {
    let query = search[1].trim();
    status.innerText = "جاري البحث عن " + query;
    window.location.href =
      "https://www.google.com/search?q=" +
      encodeURIComponent(query);
    return;
  }

  if (command.includes("جوجل") ||
      command.includes("قوقل")) {
    status.innerText = "جاري فتح جوجل";
    window.location.href = "https://google.com";
    return;
  }

  if (command.includes("يوتيوب")) {
    window.location.href = "https://youtube.com";
    return;
  }

  if (command.includes("واتساب")) {
    window.location.href = "https://wa.me/";
    return;
  }

  status.innerText = "لم أفهم الأمر، حاول مرة أخرى";
}

function listen() {
  const Speech =
    window.SpeechRecognition ||
    window.webkitSpeechRecognition;

  if (!Speech) {
    alert("افتح التطبيق في Chrome لتجربة الصوت");
    return;
  }

  const recognition = new Speech();
  recognition.lang = "ar-JO";

  recognition.onstart = () => {
    document.getElementById("status").innerText =
      "أنا أسمعك الآن 🎤";
  };

  recognition.onresult = (event) => {
    let text = event.results[0][0].transcript;

    document.getElementById("command").value = text;

    run(text);
  };

  recognition.onerror = () => {
    document.getElementById("status").innerText =
      "لم أستطع سماعك، حاول مرة أخرى";
  };

  recognition.start();
}
