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
    "PASTE_YOUR_FLOW_URL_HERE",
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
