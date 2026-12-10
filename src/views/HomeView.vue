<template>
  <div class="home">
    <section class="banner">
      <h1>Min albumsamling</h1>
      <p>En samling av musik jag gillar</p>
    </section>

    <section class="intro">
      <h2>Välkommen!</h2>
      <p>
        Musik är ett stort fritidsintresse för mig.
        Här samlar jag information om album och artister
        som jag tycker om.
      </p>
      <p>
        På sidan Albumsamling kan du se vilka album
        som finns registrerade i min samling.
      </p>
    </section>
  </div>
</template>

<style scoped>
.home {
  text-align: center;
}

.banner {
  background-image: linear-gradient(
    rgba(0, 0, 0, 0.55),
    rgba(0, 0, 0, 0.55)
  ), url('/images/banner.jpg');

  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;

  color: white;
  padding: 100px 20px;
}

.banner h1 {
  font-size: 40px;
  margin-bottom: 10px;
}

.banner p {
  font-size: 20px;
}

.intro {
  max-width: 700px;
  margin: 50px auto;
  padding: 20px;
  line-height: 1.7;
}

@media (max-width: 600px) {
  .banner {
    padding: 60px 15px;
  }

  .banner h1 {
    font-size: 30px;
  }
}
</style>