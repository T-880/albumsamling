<template>
  <div class="about">
    <h1>Om projektet</h1>

    <section>
      <h2>Arbetet med Vue.js</h2>
      <p>
        I det här projektet har jag fått bekanta mig med Vue.js
        och använda ramverket för att skapa en webbapplikation.
        Jag skapade projektet med hjälp av terminalen i Visual
        Studio Code och använde npm för att komma igång.
      </p>

      <p>
        Att komma igång med Vue.js var relativt enkelt och
        begripligt. Jag tyckte om att arbeta med ramverket
        och det fungerade bra att bygga upp webbplatsen med
        olika komponenter och Vue:s routing.
      </p>
    </section>

    <section>
      <h2>Utmaningar</h2>
      <p>
        En av de saker som var lite svårare var att få
        kommunikationen mellan webbapplikationen och
        backend-tjänsten att fungera korrekt. Framför allt
        uppstod problem med CORS när jag skulle använda
        DELETE-anrop för att radera album.
      </p>

      <p>
        Efter felsökning och justeringar i backendens
        CORS-inställningar fungerade kommunikationen som
        den skulle.
      </p>
    </section>

    <section>
      <h2>Framöver</h2>
      <p>
        Jag skulle absolut kunna tänka mig att arbeta mer
        med Vue.js. Jag tycker att ramverket är trevligt
        att arbeta med och ser det som ett användbart
        verktyg för att bygga webbapplikationer.
      </p>
    </section>
  </div>
</template>

<style scoped>
.about {
  max-width: 800px;
  margin: 40px auto;
  padding: 20px;
  line-height: 1.7;
}

h1 {
  text-align: center;
  margin-bottom: 35px;
}

section {
  background-color: white;
  padding: 20px;
  margin-bottom: 20px;
  border-radius: 6px;
  border-left: 4px solid #d4a373;
}

h2 {
  color: #333;
  margin-top: 0;
}

p {
  color: #555;
}

@media (max-width: 600px) {
  .about {
    margin: 20px auto;
    padding: 15px;
  }
}
</style>