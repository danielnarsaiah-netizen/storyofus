# storyofus
This is a tale of of meets girl.
<html>
<head>
  <meta charset="UTF-8">
  <title>Our Story</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #ffeef4;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
    }
    .story-box {
      background: #fff;
      width: 95%;
      max-width: 500px;
      padding: 20px 24px;
      border-radius: 14px;
      box-shadow: 0 12px 30px rgba(0,0,0,0.08);
    }
    h1 {
      margin-top: 0;
      font-size: 1.4rem;
      text-align: center;
      color: #d6336c;
    }
    #story-text {
      margin: 18px 0 16px 0;
      line-height: 1.4;
    }
    .choices {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    button {
      background: #d6336c;
      color: white;
      border: none;
      padding: 10px 14px;
      border-radius: 999px;
      cursor: pointer;
      font-size: 0.9rem;
    }
    button.secondary {
      background: #f3dce4;
      color: #d6336c;
    }
  </style>
</head>
<body>
  <div class="story-box">
    <h1>Daniel ❤️ Karissa</h1>
    <div id="story-text"></div>
    <div class="choices" id="choices"></div>
  </div>

  <script>
    // Define the story nodes
    const story = {
      start: {
        text: "This is a story about Daniel and Karissa. It all started on a day Karissa decided to be bold.",
        choices: [
          { text: "Tell me where", next: "first_meet" },
          { text: "Tell me why", next: "why" }
        ]
      },
      first_meet: {
        text: "You remember when we first spent real time together. You were cute. I was nervous. I tried to act normal.",
        choices: [
          { text: "What happened next", next: "date_idea" },
          { text: "Go back", next: "start" }
        ]
      },
      why: {
        text: "Because you make everything softer. You make the day nicer. You make me want to try.",
        choices: [
          { text: "Aww continue", next: "date_idea" },
          { text: "Go back", next: "start" }
        ]
      },
      date_idea: {
        text: "Imagine this. A day where I handle everything and you just show up. Food. Music. Maybe a sunset.",
        choices: [
          { text: "Yes. I want that", next: "ending" },
          { text: "Tell me another memory", next: "memory" }
        ]
      },
      memory: {
        text: "Remember that time when we joked about things nobody else would get. That is my favorite thing. Our private language.",
        choices: [
          { text: "I love that too", next: "ending" },
          { text: "Start over", next: "start" }
        ]
      },
      ending: {
        text: "That is it for now babe. I love you. There is more I can add later.",
        choices: [
          { text: "Restart story", next: "start" }
        ]
      }
    };

    function showNode(name) {
      const node = story[name];
      const storyText = document.getElementById("story-text");
      const choicesDiv = document.getElementById("choices");
      storyText.textContent = node.text;
      choicesDiv.innerHTML = "";
      node.choices.forEach((choice, index) => {
        const btn = document.createElement("button");
        btn.textContent = choice.text;
        if (index > 0) btn.classList.add("secondary");
        btn.onclick = () => showNode(choice.next);
        choicesDiv.appendChild(btn);
      });
    }

    // start
    showNode("start");
  </script>
</body>
</html>
