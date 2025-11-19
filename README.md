# Pixie-chatwidget-ai
(function () {
  const CFG = window.AI_WIDGET_CONFIG || {};
  const apiBase = CFG.apiBase || "";
  const siteId = CFG.siteId || "";

  // Main container
  const widget = document.createElement("div");
  widget.id = "ai-widget";
  widget.innerHTML = `
    <style>
      #ai-widget {
        position: fixed;
        bottom: 20px;
        right: 20px;
        width: 340px;
        font-family: Arial;
        z-index: 999999;
      }
      #ai-bubble {
        background: ${CFG.themeColor || "#2563eb"};
        color: white;
        padding: 12px;
        border-radius: 50%;
        cursor: pointer;
        text-align: center;
        font-size: 18px;
      }
      #ai-box {
        display: none;
        background: white;
        border: 1px solid #ccc;
        border-radius: 10px;
        margin-top: 10px;
      }
      #ai-messages {
        height: 250px;
        overflow-y: auto;
        padding: 10px;
      }
      .msg {
        margin: 6px 0;
      }
      .bot { color: #2563eb; }
      .user { text-align:right; }
      #ai-input-area {
        display: flex;
        padding: 10px;
      }
      #ai-input {
        flex: 1;
        padding: 8px;
        border: 1px solid #ccc;
        border-radius: 6px;
      }
      #ai-send {
        background: #2563eb;
        color:white;
        border:none;
        padding: 8px 12px;
        margin-left: 6px;
        border-radius: 6px;
        cursor:pointer;
      }
    </style>

    <div id="ai-bubble">💬</div>

    <div id="ai-box">
      <div id="ai-messages"></div>
      <div id="ai-input-area">
        <input id="ai-input" placeholder="${CFG.placeholder || "Ask me…"}" />
        <button id="ai-send">Send</button>
      </div>
    </div>
  `;

  document.body.appendChild(widget);

  const bubble = document.getElementById("ai-bubble");
  const box = document.getElementById("ai-box");
  const messages = document.getElementById("ai-messages");
  const inputEl = document.getElementById("ai-input");
  const sendBtn = document.getElementById("ai-send");

  bubble.onclick = () => {
    box.style.display = box.style.display === "none" ? "block" : "none";
  };

  function addMessage(text, type) {
    const div = document.createElement("div");
    div.className = `msg ${type}`;
    div.textContent = text;
    messages.appendChild(div);
    messages.scrollTop = messages.scrollHeight;
  }

  async function sendMessage() {
    const text = inputEl.value.trim();
    if (!text) return;

    addMessage(text, "user");
    inputEl.value = "";

    addMessage("...", "bot");

    try {
      const res = await fetch(apiBase + "/api/chat", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ siteId, message: text })
      });

      const data = await res.json();
      messages.lastChild.remove(); // remove "..."
      addMessage(data.reply, "bot");

    } catch (e) {
      messages.lastChild.remove();
      addMessage("Error contacting server", "bot");
    }
  }

  sendBtn.onclick = sendMessage;
  inputEl.onkeydown = (e) => e.key === "Enter" && sendMessage();
})();
