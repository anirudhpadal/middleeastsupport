# middleeastsupport
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Infinity Learn - Middle East Support</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap" rel="stylesheet">
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Poppins', sans-serif;
    }
    body {
      background-color: #f5f7fb;
      color: #333;
      line-height: 1.6;
    }
    header {
      background: #004aad;
      color: #fff;
      padding: 1.5rem 1rem;
      text-align: center;
    }
    header h1 {
      margin-bottom: 0.3rem;
      font-size: 1.5rem;
    }
    header p {
      font-size: 0.95rem;
      opacity: 0.9;
    }
    main {
      padding: 2rem 1rem;
      max-width: 960px;
      margin: 0 auto;
    }
    .card {
      background: #fff;
      border-radius: 16px;
      padding: 24px 20px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.06);
    }
    .card h2 {
      text-align: center;
      color: #222;
      margin-bottom: 8px;
      font-size: 1.4rem;
    }
    .card .subtitle {
      text-align: center;
      font-size: 0.9rem;
      color: #666;
      margin-bottom: 20px;
    }
    form {
      display: flex;
      flex-direction: column;
      gap: 16px;
    }
    .field {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }
    label {
      font-weight: 600;
      font-size: 0.9rem;
      color: #333;
    }
    input, select, textarea {
      width: 100%;
      padding: 10px;
      border-radius: 8px;
      border: 1px solid #cbd5e1;
      font-size: 0.95rem;
      outline: none;
      transition: border 0.2s, box-shadow 0.2s;
      background: #f9fafb;
    }
    input:focus, select:focus, textarea:focus {
      border-color: #004aad;
      box-shadow: 0 0 0 1px rgba(0,74,173,0.15);
      background: #fff;
    }
    textarea {
      resize: vertical;
      min-height: 80px;
    }
    button {
      background: #004aad;
      color: #fff;
      border: none;
      padding: 12px;
      border-radius: 8px;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.2s, transform 0.1s;
      margin-top: 8px;
    }
    button:hover {
      background: #003b87;
    }
    button:active {
      transform: scale(0.98);
    }
    #formMsg {
      text-align: center;
      margin-top: 14px;
      font-size: 0.9rem;
      display: none;
    }
    .note {
      margin-top: 12px;
      font-size: 0.8rem;
      color: #64748b;
      background: #f1f5f9;
      padding: 10px;
      border-radius: 8px;
    }

    /* WhatsApp Floating Widget */
    .whatsapp-widget {
      position: fixed;
      bottom: 20px;
      right: 20px;
      z-index: 9999;
      display: flex;
      flex-direction: column;
      align-items: flex-end;
      gap: 8px;
    }
    .whatsapp-banner {
      background: #ffffff;
      color: #111827;
      padding: 8px 12px;
      border-radius: 10px;
      font-size: 0.85rem;
      box-shadow: 0 4px 12px rgba(0,0,0,0.15);
      max-width: 220px;
    }
    .whatsapp-banner strong {
      display: block;
      font-weight: 600;
      margin-bottom: 2px;
    }
    .whatsapp-float {
      width: 56px;
      height: 56px;
      background-color: #25d366;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 6px 16px rgba(0,0,0,0.25);
      cursor: pointer;
      text-decoration: none;
    }
    .whatsapp-float img {
      width: 32px;
      height: 32px;
    }
    .whatsapp-float:hover {
      background-color: #1ebe5d;
    }

    @media (max-width: 600px) {
      header h1 {
        font-size: 1.25rem;
      }
      .card {
        padding: 18px 14px;
      }
    }
  </style>
</head>
<body>
  <header>
    <h1>Infinity Learn - Middle East Support</h1>
    <p>Student issue tracking · JEE/NEET/CBSE support</p>
  </header>

  <main>
    <section class="card">
      <h2>Student Support Form</h2>
      <p class="subtitle">Raise any class / teacher / technical / batch related concern. Your mentor will track it from here.</p>

      <form id="supportForm">
        <div class="field">
          <label for="signinNumber">Signin Number</label>
          <input id="signinNumber" name="signinNumber" type="text" required placeholder="Enter your Signin ID">
        </div>

        <div class="field">
          <label for="communicationNumber">Communication Number</label>
          <input id="communicationNumber" name="communicationNumber" type="text" required placeholder="WhatsApp / primary contact number">
        </div>

        <div class="field">
          <label for="registeredNumber">Registered Number (in CRM / Infinity Learn)</label>
          <input id="registeredNumber" name="registeredNumber" type="text" required placeholder="Number used during course registration">
        </div>

        <div class="field">
          <label for="referenceNumber">Reference Number</label>
          <input id="referenceNumber" name="referenceNumber" type="text" placeholder="If you were given a ticket / reference ID, enter here">
        </div>

        <div class="field">
          <label for="name">Student Name</label>
          <input id="name" name="name" type="text" required placeholder="Full name as per records">
        </div>

        <div class="field">
          <label for="grade">Grade</label>
          <select id="grade" name="grade" required>
            <option value="">Select Grade</option>
            <option value="1">Grade 1</option>
            <option value="2">Grade 2</option>
            <option value="3">Grade 3</option>
            <option value="4">Grade 4</option>
            <option value="5">Grade 5</option>
            <option value="6">Grade 6</option>
            <option value="7">Grade 7</option>
            <option value="8">Grade 8</option>
            <option value="9">Grade 9</option>
            <option value="10">Grade 10</option>
            <option value="11">Grade 11</option>
            <option value="12">Grade 12</option>
            <option value="13">Grade 13</option>
          </select>
        </div>

        <div class="field">
          <label for="school">School</label>
          <input id="school" name="school" type="text" required placeholder="School name">
        </div>

        <div class="field">
          <label for="city">City</label>
          <input id="city" name="city" type="text" required placeholder="City (e.g., Dubai, Riyadh)">
        </div>

        <div class="field">
          <label for="category">Category</label>
          <select id="category" name="category" required>
            <option value="">Select Category</option>
            <option value="Class Activation">Class Activation</option>
            <option value="Class Issue">Class Issue</option>
            <option value="Teacher Issue">Teacher Issue</option>
            <option value="Technical Issue">Technical Issue</option>
            <option value="Batch Changing">Batch Changing</option>
          </select>
        </div>

        <div class="field">
          <label for="description">Describe your issue</label>
          <textarea id="description" name="description" placeholder="Explain clearly what is happening. Mention dates, batch name, platform (app / website), etc."></textarea>
        </div>

        <button type="submit">Submit</button>
      </form>

      <p class="note">
        Note: For faster resolution, make sure your <strong>Signin Number</strong>, <strong>Registered Number</strong>, and <strong>Reference Number</strong> (if any) are correct. All three will be logged in our internal sheet.
      </p>

      <p id="formMsg"></p>
    </section>
  </main>

  <!-- WhatsApp Floating Widget -->
  <div class="whatsapp-widget">
    <div class="whatsapp-banner">
      <strong>Contact me for reference</strong>
      Use your registered number & reference number in the form.  
    </div>
    <a href="https://wa.me/919059065500" target="_blank" class="whatsapp-float" aria-label="Chat on WhatsApp">
      <img src="https://upload.wikimedia.org/wikipedia/commons/6/6b/WhatsApp.svg" alt="WhatsApp">
    </a>
  </div>

  <script>
    // 🔗 CONFIG: Paste your Apps Script Web App URL after you deploy it
    const CONFIG = {
      GAS_URL: "PASTE_YOUR_APPS_SCRIPT_WEB_APP_URL_HERE"
    };

    const form = document.getElementById("supportForm");
    const msg = document.getElementById("formMsg");

    form.addEventListener("submit", async (e) => {
      e.preventDefault();

      msg.style.display = "block";
      msg.style.color = "#004aad";
      msg.textContent = "Submitting...";

      const data = Object.fromEntries(new FormData(form).entries());

      try {
        const res = await fetch(CONFIG.GAS_URL, {
          method: "POST",
          body: JSON.stringify(data),
          headers: { "Content-Type": "application/json" }
        });

        // We don't rely on response body (Apps Script sometimes returns opaque in prod)
        msg.style.color = "#16a34a";
        msg.textContent = "✅ Submitted successfully! Our team will review your ticket.";
        form.reset();
      } catch (err) {
        console.error("Submission error:", err);
        msg.style.color = "#b91c1c";
        msg.textContent = "❌ Error submitting form. Please try again or contact your mentor.";
      }
    });
  </script>
</body>
</html>
