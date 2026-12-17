---

title: Check Support
nav_order: 50
permalink: /check-support

---

<style>
.support-page {
  max-width: 620px;
  margin: 2rem auto;
  font-family: inherit;
}

.support-card {
  border: 1px solid #e2e8f0;
  border-radius: 14px;
  overflow: hidden;
  background: #ffffff;
  box-shadow: 0 8px 28px rgba(0,0,0,0.07);
}

.support-header {
  background: #1e497d;
  color: white;
  padding: 28px 32px;
  text-align: center;
}

.support-header h2 {
  color: white;
  margin: 0 0 8px;
  font-size: 1.6rem;
}

.support-header p {
  margin: 0;
  color: #e1eaf5;
  font-size: 0.95rem;
}

.support-body {
  padding: 32px;
}

.support-label {
  display: block;
  font-weight: 600;
  margin-bottom: 10px;
  color: #334155;
}

.support-description {
  font-size: 0.95rem;
  line-height: 1.7;
  color: #475569;
  margin: 0 0 24px;
}

.support-input {
  width: 100%;
  padding: 13px 15px;
  font-size: 1rem;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  box-sizing: border-box;
}

.support-input:focus {
  outline: 2px solid #2563eb;
  border-color: #2563eb;
}

.support-button {
  width: 100%;
  margin-top: 20px;
  padding: 14px;
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
}

.support-button:hover {
  background: #1d4ed8;
}

.support-button:disabled {
  opacity: 0.6;
  cursor: wait;
}

.support-result {
  margin-top: 24px;
  padding: 18px;
  border-radius: 8px;
  text-align: center;
  background: #eff6ff;
  color: #1e40af;
  font-weight: 600;
  display: none;
}

.support-result.success {
  background: #ecfdf5;
  color: #065f46;
}

.support-result.error {
  background: #fef2f2;
  color: #991b1b;
}

.support-footer {
  text-align: center;
  font-size: 0.85rem;
  color: #64748b;
  margin-top: 18px;
}

.trip-card {
  background: #ffffff;
  border: 1px solid #d1fae5;
  border-radius: 10px;
  padding: 20px;
  margin-top: 16px;
  text-align: center;
}

.trip-card h4 {
  margin: 0 0 10px;
  color: #1e497d;
  font-size: 1.15rem;
}

.trip-card p {
  margin: 0 0 8px;
  color: #64748b;
  font-size: 0.9rem;
}

.trip-amount {
  color: #047857;
  font-size: 1.6rem;
  font-weight: 700;
}

.trip-updated {
  margin-top: 14px !important;
  padding-top: 10px;
  border-top: 1px solid #e2e8f0;
  color: #64748b !important;
  font-size: 0.8rem !important;
  font-weight: 400;
  text-align: center;
}

@media (max-width: 600px) {
  .support-body {
    padding: 22px;
  }

  .support-header {
    padding: 24px 20px;
  }
}
</style>

<div class="support-page">

  <div class="support-card">

    <div class="support-header">
      <h2>Mission Trip Support</h2>
      <p>Check how much financial support you have received.</p>
    </div>

    <div class="support-body">

  	<p class="support-description">
    Enter your 6-digit Student ID below to check the remaining balance toward your mission trip.
    The amount displayed reflects the most recently
    recorded balances.
  	</p>

      <form id="supportForm">

        <label class="support-label" for="studentId">
          Student ID (6-digit, all numbers)
        </label>

        <input
          class="support-input"
          type="text"
          id="studentId"
          placeholder="Enter your Student ID"
          autocomplete="off"
          required
        >

        <button
          class="support-button"
          type="submit"
          id="supportButton">
          Check Support Status
        </button>

      </form>

      <div
        id="result"
        class="support-result"
        role="status"
        aria-live="polite">
      </div>

      <div class="support-footer">
        Enter your Student ID to view your current support amount.
      </div>

    </div>

  </div>

</div>

<script>
(function () {
  const form = document.getElementById("supportForm");
  const input = document.getElementById("studentId");
  const button = document.getElementById("supportButton");
  const result = document.getElementById("result");

  const FLOW_URL = "https://default1335bf5f5973451fba39bd3fb3a70f.a6.environment.api.powerplatform.com:443/powerautomate/automations/direct/cu/01/workflows/130ac4ded145474997cee88a3cbf7869/triggers/manual/paths/invoke?api-version=1&sp=%2Ftriggers%2Fmanual%2Frun&sv=1.0&sig=g6RvTLcUikCsEliNcNGn52z2kNB7CVjgFt9ZkTgcrWI";

  function showResult(message, status) {
    result.textContent = message;
    result.className = "support-result " + status;
    result.style.display = "block";
  }

  form.addEventListener("submit", async function (event) {
    event.preventDefault();

    const id = input.value.trim();

    if (!id) {
      showResult("Please enter your Student ID.", "error");
      return;
    }

    button.disabled = true;
    button.textContent = "Checking...";
    showResult("Looking up your support amount...", "");

    try {
      const response = await fetch(FLOW_URL, {
        method: "POST",
        headers: {
          "Content-Type": "application/json"
        },
        body: JSON.stringify({
          studentId: id
        })
      });

      if (!response.ok) {
        throw new Error("HTTP " + response.status);
      }

      const data = await response.json();

      if (data.found && Array.isArray(data.records) && data.records.length > 0) {

        result.innerHTML = "";

        const heading = document.createElement("h3");
        heading.textContent = "Your Mission Trip Support";
        result.appendChild(heading);

        data.records.forEach(record => {

          const tripName = record.TripName;
          const amount = Number(record.RemainingBalance);
          const lastUpdated = record.LastUpdated;

          if (!Number.isFinite(amount)) {
            return;
          }

          const tripCard = document.createElement("div");
          tripCard.className = "trip-card";

          const tripTitle = document.createElement("h4");
          tripTitle.textContent = tripName;

          const amountLabel = document.createElement("p");
          amountLabel.textContent = "Remaining Balance";

          const amountValue = document.createElement("div");
          amountValue.className = "trip-amount";
          amountValue.textContent = amount.toLocaleString("en-US", {
            style: "currency",
            currency: "USD"
          });

          tripCard.appendChild(tripTitle);
          tripCard.appendChild(amountLabel);
          tripCard.appendChild(amountValue);
          if (lastUpdated) {
            const updatedText = document.createElement("p");
            updatedText.className = "trip-updated";

            updatedText.textContent = "Last Updated: " + lastUpdated;

            tripCard.appendChild(updatedText);
          }

          result.appendChild(tripCard);
        });

        result.className = "support-result success";
        result.style.display = "block";

      } else {
        showResult(
          "No support record was found for that Student ID.",
          "error"
        );
      }
      
    } catch (error) {
      showResult(
        "We couldn't retrieve your support amount. Please try again later.",
        "error"
      );
      console.error("Support lookup error:", error);
    } finally {
      button.disabled = false;
      button.textContent = "Check Support Status";
    }
  });
})();
</script>
