---

title: Check Support
nav_order: 50
permalink: /check-support

---

<div>
  <input
    type="text"
    id="studentId"
    placeholder="Enter your Student ID">

  <button onclick="lookupSupport()">
    Check Status
  </button>

  <p id="result"></p>
</div>

<script>

async function lookupSupport() {

  const id =
    document.getElementById("studentId").value.trim();

  document.getElementById("result").innerText =
    "Checking...";

  const response = await fetch(
    "https://default1335bf5f5973451fba39bd3fb3a70f.a6.environment.api.powerplatform.com:443/powerautomate/automations/direct/cu/31/workflows/d3049e50508b4822a4a6b60bb9f3cdfb/triggers/manual/paths/invoke?api-version=1&sp=%2Ftriggers%2Fmanual%2Frun&sv=1.0&sig=VwhWA3zOO5lkwJBWnKraM2OQZIDNYmZ92u0iUbTdhxY",
    {
      method: "POST",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify({
        studentId: id
      })
    }
  );

  const data = await response.json();

  if (data.found) {
    document.getElementById("result").innerText =
      "Amount Received: $" + data.amount;
  } else {
    document.getElementById("result").innerText =
      "Student ID not found.";
  }
}

</script>
