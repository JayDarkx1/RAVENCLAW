
// ==UserScript==
// @name         RAVENCLAW AI - Universal School Assistant
// @namespace    ravenclaw.ai.school
// @version      2.0.0
// @description  Online-first AI school assistant with local fallbacks
// @match        *://*/*
// @run-at       document-idle
// @grant        none
// @require      https://js.puter.com/v2/
// ==/UserScript==

(() => {
  "use strict";

  if (window.__RAVENCLAW_LOADED__) return;
  window.__RAVENCLAW_LOADED__ = true;

  const STORAGE = {
    chats: "ravenclaw_chats_v2",
    notes: "ravenclaw_notes_v2",
    position: "ravenclaw_position_v2"
  };

  const read = (key, fallback) => {
    try {
      return JSON.parse(localStorage.getItem(key)) ?? fallback;
    } catch {
      return fallback;
    }
  };

  const save = (key, value) => {
    try {
      localStorage.setItem(key, JSON.stringify(value));
      return true;
    } catch {
      return false;
    }
  };

  let chats = read(STORAGE.chats, []);
  let notes = read(STORAGE.notes, []);
  let localSession = null;
  let busy = false;
  let currentImage = null;
  let activeTab = "chat";
  let onlineReady = false;
  let onlineLoading = false;

  const SYSTEM_PROMPT = `
You are RAVENCLAW, a helpful school and programming assistant.

Your responsibilities:
- Explain school subjects clearly.
- Teach concepts step by step.
- Help students understand homework.
- Explain programming and debugging.
- Help organize notes.
- Create study plans.
- Give accurate and age-appropriate responses.

Rules:
- Be friendly, clear and educational.
- Explain difficult ideas simply.
- Do not invent facts.
- Admit uncertainty.
- Never request passwords.
- Do not help bypass school security.
- Encourage independent learning.
`;

  const root = document.createElement("div");
  root.id = "ravenclaw-root";
  document.documentElement.appendChild(root);

  const shadow = root.attachShadow({ mode: "open" });

  shadow.innerHTML = `
    <style>
      * { box-sizing:border-box; }

      #launcher {
        position:fixed;
        right:22px;
        bottom:22px;
        width:62px;
        height:62px;
        border-radius:50%;
        border:2px solid #ff354b;
        background:#100d0f;
        color:white;
        font-size:29px;
        cursor:pointer;
        z-index:2147483647;
        box-shadow:0 0 24px #ed183b77;
      }

      #launcher:hover {
        background:#a80e29;
        transform:scale(1.05);
      }

      #panel {
        position:fixed;
        right:22px;
        bottom:96px;
        width:min(430px,calc(100vw - 24px));
        height:min(680px,calc(100dvh - 120px));
        display:none;
        flex-direction:column;
        overflow:hidden;
        border:1px solid #d72b43;
        border-radius:17px;
        background:#090909;
        color:#f8f8f8;
        z-index:2147483646;
        box-shadow:0 0 35px #000b,0 0 25px #9c102b44;
        font-family:Arial,sans-serif;
      }

      #panel.open { display:flex; }

      #header {
        display:flex;
        align-items:center;
        justify-content:space-between;
        padding:12px;
        background:linear-gradient(110deg,#090909,#390b15);
        border-bottom:1px solid #a51b32;
        cursor:move;
        user-select:none;
      }

      #brand {
        font-size:19px;
        font-weight:900;
        letter-spacing:2px;
        color:#ff344d;
      }

      #subtitle {
        color:#b9b9b9;
        font-size:9px;
        margin-top:4px;
        letter-spacing:1px;
      }

      .header-btn {
        background:#211014;
        border:1px solid #813044;
        border-radius:7px;
        color:white;
        padding:7px 10px;
        cursor:pointer;
      }

      #status {
        padding:9px 12px;
        background:#111;
        color:#aaa;
        border-bottom:1px solid #332026;
        font-size:10px;
      }

      #engine { color:#ffb45e; font-weight:bold; }

      #tabs {
        display:flex;
        gap:6px;
        padding:8px;
        background:#111;
        border-bottom:1px solid #44202b;
      }

      .tab {
        flex:1;
        padding:9px 3px;
        border:1px solid #45232d;
        border-radius:8px;
        background:#1a1517;
        color:#ccc;
        cursor:pointer;
        font-size:11px;
      }

      .tab.active {
        background:#9f1831;
        color:white;
        border-color:#ff4059;
      }

      #content {
        display:flex;
        flex:1;
        min-height:0;
        flex-direction:column;
        overflow:hidden;
      }

      #messages {
        flex:1;
        min-height:0;
        overflow-y:auto;
        padding:12px;
        display:flex;
        flex-direction:column;
        gap:12px;
      }

      .message {
        max-width:94%;
        padding:11px;
        border-radius:11px;
        font-size:13px;
        line-height:1.55;
        white-space:pre-wrap;
        overflow-wrap:anywhere;
      }

      .assistant {
        align-self:flex-start;
        background:#201519;
        border:1px solid #713044;
      }

      .user {
        align-self:flex-end;
        background:#94182e;
        border:1px solid #e43a54;
      }

      .message-label {
        color:#ff687e;
        font-size:9px;
        font-weight:bold;
        letter-spacing:1px;
        margin-bottom:5px;
      }

      #composer {
        padding:10px;
        background:#111;
        border-top:1px solid #542330;
      }

      #prompt,.note-input {
        width:100%;
        background:#191619;
        border:1px solid #59303a;
        border-radius:9px;
        padding:10px;
        color:white;
        font:13px Arial,sans-serif;
        outline:none;
      }

      #prompt {
        min-height:65px;
        max-height:130px;
        resize:vertical;
      }

      #prompt:focus,.note-input:focus {
        border-color:#ff4059;
      }

      .actions {
        display:flex;
        gap:7px;
        margin-top:8px;
      }

      .action {
        flex:1;
        padding:10px 5px;
        border:1px solid #783143;
        border-radius:8px;
        background:#29151b;
        color:white;
        cursor:pointer;
        font-size:11px;
      }

      .action.primary {
        background:#b21936;
        border-color:#ff4059;
      }

      .action:disabled {
        opacity:.5;
        cursor:not-allowed;
      }

      .page {
        padding:13px;
        overflow-y:auto;
        height:100%;
      }

      .page h3 {
        color:#ff4059;
        font-size:14px;
      }

      .note-card {
        background:#20171b;
        border:1px solid #59303a;
        padding:11px;
        border-radius:9px;
        margin:10px 0;
        font-size:12px;
        overflow-wrap:anywhere;
      }

      .note-card button {
        margin-top:8px;
        background:#73182a;
        border:1px solid #bb354e;
        border-radius:6px;
        color:white;
        padding:6px 10px;
        cursor:pointer;
      }

      .note-input {
        margin:5px 0;
      }

      #footer {
        text-align:center;
        color:#8b7479;
        font-size:9px;
        padding:8px;
        background:#0b090a;
      }

      @media(max-width:480px) {
        #panel {
          right:8px;
          bottom:75px;
          width:calc(100vw - 16px);
          height:calc(100dvh - 90px);
        }
        #launcher {
          right:14px;
          bottom:12px;
        }
      }
    </style>

    <button id="launcher" title="Open RAVENCLAW">♟</button>

    <section id="panel">
      <header id="header">
        <div>
          <div id="brand">RAVENCLAW</div>
          <div id="subtitle">UNIVERSAL AI SCHOOL ASSISTANT</div>
        </div>
        <div>
          <button class="header-btn" id="clear">↺</button>
          <button class="header-btn" id="minimize">−</button>
        </div>
      </header>

      <div id="status">
        AI ENGINE: <span id="engine">CONNECTING...</span>
      </div>

      <nav id="tabs">
        <button class="tab active" data-tab="chat">CHAT</button>
        <button class="tab" data-tab="notes">NOTES</button>
        <button class="tab" data-tab="tools">TOOLS</button>
      </nav>

      <main id="content"></main>

      <footer id="footer">
        RAVENCLAW V2.0 · ONLINE FIRST · LOCAL FALLBACK
      </footer>
    </section>

    <input id="image-file" type="file" accept="image/*" hidden>
  `;

  const $ = id => shadow.getElementById(id);
  const content = $("content");

  function setStatus(message, online = false) {
    $("engine").textContent = message;
    $("engine").style.color =
      online ? "#66e69b" : "#ffb45e";
  }

  function addMessage(role, text) {
    const wrapper = document.createElement("div");
    wrapper.className = "message " + role;

    const label = document.createElement("div");
    label.className = "message-label";
    label.textContent =
      role === "user" ? "YOU" : "RAVENCLAW";

    const body = document.createElement("div");
    body.textContent = text;

    wrapper.append(label, body);
    $("messages").appendChild(wrapper);
    $("messages").scrollTop = $("messages").scrollHeight;

    return body;
  }

  function saveChat(role, text) {
    chats.push({
      role,
      text,
      time: Date.now()
    });

    if (chats.length > 100) {
      chats = chats.slice(-100);
    }

    save(STORAGE.chats, chats);
  }

  // ONLINE AI: PUTER
  async function initializeOnlineAI() {
    if (onlineReady) return true;
    if (onlineLoading) return false;

    onlineLoading = true;
    setStatus("CHECKING ONLINE AI...");

    try {
      if (!window.puter?.ai?.chat) {
        throw new Error("Puter SDK unavailable");
      }

      onlineReady = true;
      setStatus("ONLINE AI AVAILABLE", true);
      return true;

    } catch (error) {
      console.warn("Online AI unavailable:", error);
      onlineReady = false;
      return false;

    } finally {
      onlineLoading = false;
    }
  }

  function getAIText(result) {
    if (typeof result === "string") return result;

    if (result?.message?.content) {
      const content = result.message.content;

      if (typeof content === "string") return content;

      if (Array.isArray(content)) {
        return content
          .map(item => item.text || "")
          .join("\n");
      }
    }

    if (result?.text) return result.text;

    return String(result ?? "");
  }

  // CHROME BUILT-IN AI BACKUP
  async function initializeLocalAI() {
    try {
      if (!("LanguageModel" in window)) {
        return false;
      }

      const availability =
        await window.LanguageModel.availability();

      if (availability === "unavailable") {
        return false;
      }

      localSession = await window.LanguageModel.create({
        initialPrompts: [
          {
            role: "system",
            content: SYSTEM_PROMPT
          }
        ]
      });

      return true;

    } catch (error) {
      console.warn("Local AI unavailable:", error);
      localSession = null;
      return false;
    }
  }

  // SIMPLE OFFLINE FALLBACK
  function offlineTutor(question) {
    const q = question.toLowerCase();

    if (/^(hi|hello|hey)\b/.test(q)) {
      return "Hello! I'm RAVENCLAW. What are we learning today?";
    }

    if (/what can you do|help me|features/.test(q)) {
      return "RAVENCLAW can help with:\n\n" +
        "• Math and science explanations\n" +
        "• English and writing guidance\n" +
        "• History and geography\n" +
        "• Programming and debugging\n" +
        "• Study notes and organization\n\n" +
        "You are currently using offline fallback mode.";
    }

    if (/math|equation|solve/.test(q)) {
      return "Let's solve this step by step:\n\n" +
        "1. Identify what the question asks.\n" +
        "2. Write down the given information.\n" +
        "3. Choose the correct formula.\n" +
        "4. Work through the calculation.\n" +
        "5. Check your answer.\n\n" +
        "For a detailed solution, reconnect to online AI.";
    }

    if (/code|python|javascript|html|error|bug/.test(q)) {
      return "I can help troubleshoot your code.\n\n" +
        "Please include your programming language, " +
        "the code and the error message.";
    }

    return "RAVENCLAW is currently offline.\n\n" +
      "Your messages and notes are still available locally. " +
      "Reconnect to the internet to use online AI.";
  }

  async function askAI(question) {
    // FIRST: ONLINE PUTER AI
    if (navigator.onLine) {
      try {
        if (!onlineReady) {
          await initializeOnlineAI();
        }

        if (onlineReady && window.puter?.ai?.chat) {
          setStatus("ONLINE AI PROCESSING", true);

          const result = await window.puter.ai.chat(
            SYSTEM_PROMPT + "\n\nStudent question:\n" + question
          );

          const answer = getAIText(result);

          if (answer.trim()) {
            setStatus("ONLINE AI CONNECTED", true);
            return answer;
          }
        }
      } catch (error) {
        console.warn("Online AI error:", error);
        setStatus("ONLINE AI FAILED - TRYING BACKUP");
        onlineReady = false;
      }
    }

    // SECOND: CHROME BUILT-IN AI
    if (localSession) {
      try {
        setStatus("LOCAL AI ACTIVE", true);

        const result = await localSession.prompt(question);

        return typeof result === "string"
          ? result
          : getAIText(result);

      } catch (error) {
        console.warn("Local AI error:", error);
        localSession = null;
      }
    }

    // THIRD: OFFLINE TUTOR
    setStatus("OFFLINE TUTOR MODE");
    return offlineTutor(question);
  }

  async function extractImageText(file) {
    if (!("TextDetector" in window)) {
      return "Image attached, but image text recognition " +
        "is not supported. Please type the question.";
    }

    try {
      const bitmap = await createImageBitmap(file);
      const detector = new TextDetector();
      const results = await detector.detect(bitmap);

      bitmap.close();

      return results
        .map(item => item.rawValue)
        .join("\n") ||
        "No readable text detected.";

    } catch (error) {
      return "Image reading unavailable. Please type the question.";
    }
  }

  function renderChat() {
    content.innerHTML = `
      <div id="messages"></div>
      <div id="composer">
        <textarea id="prompt"
          placeholder="Ask RAVENCLAW anything..."></textarea>
        <div id="image-preview"
          style="display:none;color:#ff7183;font-size:11px;padding:6px">
        </div>
        <div class="actions">
          <button class="action" id="attach">📎 IMAGE</button>
          <button class="action primary" id="send">➤ SEND</button>
        </div>
      </div>
    `;

    const messages = $("messages");

    if (!chats.length) {
      const welcome = document.createElement("div");
      welcome.className = "message assistant";
      welcome.textContent =
        "Welcome to RAVENCLAW!\n\n" +
        "Your AI school assistant is ready.\n\n" +
        "Ask questions, learn new topics, debug code " +
        "and organize your notes.";
      messages.appendChild(welcome);

    } else {
      chats.forEach(item => {
        const wrapper = document.createElement("div");
        wrapper.className = "message " + item.role;

        const label = document.createElement("div");
        label.className = "message-label";
        label.textContent =
          item.role === "user" ? "YOU" : "RAVENCLAW";

        const body = document.createElement("div");
        body.textContent = item.text;

        wrapper.append(label, body);
        messages.appendChild(wrapper);
      });
    }

    $("send").addEventListener("click", sendMessage);

    $("prompt").addEventListener("keydown", event => {
      if (event.key === "Enter" && !event.shiftKey) {
        event.preventDefault();
        sendMessage();
      }
    });

    $("attach").addEventListener("click", () => {
      $("image-file").click();
    });

    $("image-file").addEventListener("change", event => {
      const file = event.target.files[0];

      if (!file || !file.type.startsWith("image/")) return;

      if (file.size > 8 * 1024 * 1024) {
        alert("Image must be smaller than 8 MB.");
        event.target.value = "";
        return;
      }

      currentImage = file;

      $("image-preview").style.display = "block";
      $("image-preview").textContent =
        "Attached: " + file.name;

      event.target.value = "";
    });
  }

  async function sendMessage() {
    if (busy) return;

    const prompt = $("prompt");
    const question = prompt.value.trim();

    if (!question && !currentImage) return;

    busy = true;
    $("send").disabled = true;

    let finalQuestion =
      question || "Please help me understand this image.";

    if (currentImage) {
      const imageText = await extractImageText(currentImage);

      finalQuestion +=
        "\n\nImage text:\n" + imageText;

      currentImage = null;
      $("image-preview").style.display = "none";
    }

    prompt.value = "";

    addMessage("user", finalQuestion);
    saveChat("user", finalQuestion);

    const output = addMessage("assistant", "Thinking...");

    try {
      const answer = await askAI(finalQuestion);

      output.textContent = answer;
      saveChat("assistant", answer);

    } catch (error) {
      output.textContent = "Something went wrong. Please try again.";
      console.error(error);

    } finally {
      busy = false;
      $("send").disabled = false;
      prompt.focus();
    }
  }

  function renderNotes() {
    content.innerHTML = `
      <div class="page">
        <h3>YOUR PRIVATE NOTES</h3>

        <input class="note-input" id="note-title"
          placeholder="Note title">

        <textarea class="note-input" id="note-body"
          placeholder="Write your notes..."
          style="height:120px;resize:vertical"></textarea>

        <button class="action primary" id="save-note">
          SAVE NOTE
        </button>

        <div id="note-list"></div>
      </div>
    `;

    const list = $("note-list");

    function refresh() {
      list.replaceChildren();

      if (!notes.length) {
        const empty = document.createElement("p");
        empty.textContent = "No notes saved yet.";
        list.appendChild(empty);
      }

      notes.forEach((note, index) => {
        const card = document.createElement("div");
        card.className = "note-card";

        const title = document.createElement("strong");
        title.textContent = note.title;

        const body = document.createElement("p");
        body.textContent = note.body;

        const remove = document.createElement("button");
        remove.textContent = "DELETE";

        remove.addEventListener("click", () => {
          notes.splice(index, 1);
          save(STORAGE.notes, notes);
          refresh();
        });

        card.append(title, body, remove);
        list.appendChild(card);
      });
    }

    $("save-note").addEventListener("click", () => {
      const title = $("note-title").value.trim();
      const body = $("note-body").value.trim();

      if (!title || !body) {
        alert("Enter a title and some note content.");
        return;
      }

      notes.unshift({
        title,
        body,
        time: Date.now()
      });

      if (!save(STORAGE.notes, notes)) {
        notes.shift();
        alert("Could not save your note.");
        return;
      }

      $("note-title").value = "";
      $("note-body").value = "";

      refresh();
    });

    refresh();
  }

  function renderTools() {
    content.innerHTML = `
      <div class="page">
        <h3>RAVENCLAW TOOLS</h3>

        <div class="note-card">
          <strong>STUDY PLANNER</strong>
          <p>Create a study plan with AI.</p>
          <button id="study">CREATE PLAN</button>
        </div>

        <div class="note-card">
          <strong>EXPLAIN A CONCEPT</strong>
          <p>Ask RAVENCLAW to teach you something.</p>
          <button id="explain">OPEN TUTOR</button>
        </div>

        <div class="note-card">
          <strong>CHAT HISTORY</strong>
          <p>${chats.length} saved messages.</p>
          <button id="history">VIEW HISTORY</button>
        </div>

        <div class="note-card">
          <strong>AI CONNECTION</strong>
          <p>Check the current AI connection.</p>
          <button id="connection">CHECK CONNECTION</button>
        </div>

        <div class="note-card">
          <strong>LOCAL DATA</strong>
          <p>Saved chats and notes are stored in this browser.</p>
          <button id="clear-data">CLEAR ALL LOCAL DATA</button>
        </div>
      </div>
    `;

    $("study").onclick = () => {
      switchTab("chat");
      $("prompt").value =
        "Create a realistic study plan for my next study session.";
      $("prompt").focus();
    };

    $("explain").onclick = () => {
      switchTab("chat");
      $("prompt").focus();
    };

    $("history").onclick = () => {
      const history = chats.map(item =>
        item.role.toUpperCase() + ": " + item.text
      ).join("\n\n");

      const output = document.createElement("pre");
      output.textContent = history || "No history yet.";
      output.style.whiteSpace = "pre-wrap";
      output.style.fontSize = "11px";
      output.style.overflowWrap = "anywhere";

      content.querySelector(".page").appendChild(output);
    };

    $("connection").onclick = async () => {
      if (!navigator.onLine) {
        setStatus("NO INTERNET CONNECTION");
        return;
      }

      const ready = await initializeOnlineAI();

      if (!ready) {
        setStatus("ONLINE AI UNAVAILABLE");
      }
    };

    $("clear-data").onclick = () => {
      if (!confirm("Delete all RAVENCLAW chats and notes?")) return;

      chats = [];
      notes = [];

      save(STORAGE.chats, chats);
      save(STORAGE.notes, notes);

      renderTools();
    };
  }

  function switchTab(tab) {
    activeTab = tab;

    shadow.querySelectorAll(".tab").forEach(button => {
      button.classList.toggle(
        "active",
        button.dataset.tab === tab
      );
    });

    if (tab === "chat") renderChat();
    if (tab === "notes") renderNotes();
    if (tab === "tools") renderTools();
  }

  $("tabs").addEventListener("click", event => {
    const button = event.target.closest("[data-tab]");
    if (button) switchTab(button.dataset.tab);
  });

  $("launcher").addEventListener("click", () => {
    $("panel").classList.toggle("open");

    if ($("panel").classList.contains("open")) {
      switchTab(activeTab);
    }
  });

  $("minimize").addEventListener("click", () => {
    $("panel").classList.remove("open");
  });

  $("clear").addEventListener("click", () => {
    if (!confirm("Clear current chat history?")) return;

    chats = [];
    save(STORAGE.chats, chats);

    if (activeTab === "chat") renderChat();
  });

  window.addEventListener("online", () => {
    initializeOnlineAI();
  });

  window.addEventListener("offline", () => {
    onlineReady = false;
    setStatus("OFFLINE - LOCAL FALLBACK");
  });

  document.addEventListener("keydown", event => {
    if (
      event.altKey &&
      event.shiftKey &&
      event.key.toLowerCase() === "r"
    ) {
      if (
        ["INPUT", "TEXTAREA"].includes(
          document.activeElement.tagName
        )
      ) return;

      event.preventDefault();

      $("panel").classList.toggle("open");

      if ($("panel").classList.contains("open")) {
        switchTab(activeTab);
      }
    }
  });

  // DRAGGABLE WINDOW
  let dragging = false;
  let startX = 0;
  let startY = 0;
  let initialRight = 22;
  let initialBottom = 96;

  $("header").addEventListener("pointerdown", event => {
    if (event.target.closest("button")) return;

    const rect = $("panel").getBoundingClientRect();

    dragging = true;
    startX = event.clientX;
    startY = event.clientY;
    initialRight = window.innerWidth - rect.right;
    initialBottom = window.innerHeight - rect.bottom;

    $("header").setPointerCapture(event.pointerId);
  });

  $("header").addEventListener("pointermove", event => {
    if (!dragging) return;

    const dx = event.clientX - startX;
    const dy = event.clientY - startY;
    const rect = $("panel").getBoundingClientRect();

    const right = Math.max(
      4,
      Math.min(
        window.innerWidth - rect.width - 4,
        initialRight - dx
      )
    );

    const bottom = Math.max(
      4,
      Math.min(
        window.innerHeight - rect.height - 4,
        initialBottom - dy
      )
    );

    $("panel").style.right = right + "px";
    $("panel").style.bottom = bottom + "px";
  });

  $("header").addEventListener("pointerup", () => {
    dragging = false;
  });

  // INITIALIZATION
  renderChat();

  initializeOnlineAI().then(async ready => {
    if (!ready) {
      await initializeLocalAI();

      if (localSession) {
        setStatus("LOCAL AI READY", true);
      } else {
        setStatus("OFFLINE TUTOR MODE");
      }
    }
  });

})();
</script>
