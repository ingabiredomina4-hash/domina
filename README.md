 <!DOCTYPE html>
<html lang="rw">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>THE KINSLEY BLAKE HANNER HEATH POST</title>

  <style>
    body{
      font-family: Arial, sans-serif;
      margin:0;
      padding:0;
      background:#f4f9ff;
      
    }

    header{
      background:#0077b6;
      color:white;
      text-align:center;
      padding:25px;
    }

    /* TITLE MOVING ANIMATION */
    header h1{
      margin:0;
      font-size:40px;
      animation: moveTitle 3s infinite alternate,
                 colorChange 5s infinite;
    }

    @keyframes moveTitle {
      from{
        transform: translateX(-20px);
      }
      to{
        transform: translateX(20px);
      }
    }

    @keyframes colorChange {
      0% { color: white; }
      25% { color: yellow; }
      50% { color: lime; }
      75% { color: cyan; }
      100% { color: pink; }
    }

    /* SLIDESHOW */
    .slideshow-container{
      width:90%;
      max-width:900px;
      height:400px;
      margin:30px auto;
      position:relative;
      overflow:hidden;
      border-radius:20px;
      box-shadow:0 4px 15px rgba(0,0,0,0.3);
    }

    .slide{
      position:absolute;
      width:100%;
      height:100%;
      opacity:0;
      transition:opacity 1s ease-in-out;
    }

    .slide img{
      width:100%;
      height:100%;
      object-fit:cover;
    }

    .active{
      opacity:1;
    }

    .services{
      display:grid;
      grid-template-columns: repeat(auto-fit, minmax(250px,1fr));
      gap:20px;
      padding:40px;
    }

    .card{
      background:white;
      border-radius:15px;
      padding:25px;
      box-shadow:0 4px 10px rgba(0,0,0,0.1);
      transition:0.3s;
    }

    .card:hover{
      transform:translateY(-5px) scale(1.03);
    }

    .card h2{
      color:#0077b6;
    }

    footer{
      background:#023e8a;
      color:white;
      text-align:center;
      padding:15px;
      margin-top:20px;
    }
  </style>
</head>

<body>

  <header>
    <h1 id="main-title"> <marquee><i>THE KINSLEY BLAKE HANNER HEATH POST</i></marquee> </h1>
    <p>Quality Healthcare Services For Everyone</p>
    <h6>
    <div>
    
    </div>
    </h6>
  </header>

  <!-- SLIDESHOW IMAGES -->
  <div class="slideshow-container">

    <div class="slide active"><
      <img src="PXL_20260531_110838127.jpg" alt="Hospital">
    </div>

    <div class="slide">
      <img src="PXL_20260531_111544512.jpeg" alt="Doctor">
    </div>

    <div class="slide">
      <img src="PXL_20260531_110956605.jpg" alt="Medical">
    </div>

    <div class="slide">
      <img src="PXL_20260531_113054411.jpg" alt="Healthcare">
    </div>
<img src="PXL_20260531_111603336.jpg">
  </div>
  <div>

</div>
  <section class="services">

    <div class="card">
      <img src="PXL_20260531_113716227.jpg">
      <h2>🩺 Consultation</h2>
      <p>Professional medical consultation with experienced doctors.</p>
    </div>

    <div class="card">
      <img src="PXL_20260531_113054411.jpg" alt="Laboratory">
      <h2>🧪 Laboratory</h2>
      <p>Modern laboratory services with accurate medical tests.</p>
    </div>

    <div class="card">
      <img src="PXL_20260531_111255515.jpg"
      <h2>👶 Maternity </h2>
      <p>Safe maternity care for mothers and newborn babies.</p>
    </div>

    <div class="card">
      <img src="PXL_20260531_113716227.jpg">
      <h2>💉 Vaccination</h2>
      <p>Vaccination services for children and adults.</p>
    </div>

    <div class="card">
      <img src="PXL_20260531_111122371.jpg">
      <h2>ophthalmology</h2>
      <p>24/7 emergency medical support and treatment.</p>
    </div>

    <div class="card">
      <img src="PXL_20260531_111544512.jpg">
      <h2>🏥 Pharmacy</h2>
      <p>Quality medicines and healthcare products available.</p>
    </div>

  </section>

  <footer>
  <h1><p>© 2026 THE KINSLEY BLAKE HANNER HEATH POST| All Rights Reserved</p>
  </footer>

  <script>

    // TITLE CLICK
    const title = document.getElementById("main-title");

    title.addEventListener("click", function() {
      title.innerHTML = "Welcome to THE KINSLEY Health Center!";
    });

    // CHANGE TAB TITLE
    setTimeout(() => {
      document.title = "Welcome to KINSLEY BLAKE HANNER HEATH POST";
    }, 3000);

    // IMAGE SLIDESHOW
    let slides = document.querySelectorAll(".slide");
    let index = 0;

    function showSlides(){
      slides.forEach(slide => {
        slide.classList.remove("active");
      });

      index++;

      if(index >= slides.length){
        index = 0;
      }

      slides[index].classList.add("active");
    }

    setInterval(showSlides, 3000);

  </script>

</body>
</html>
<!DOCTYPE html>
<html lang="rw">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>THE KINSLEY blake hanner Health post </title>

<style>

*{
  margin:0;
  padding:0;
  box-sizing:border-box;
}

body{
  font-family:Arial, sans-serif;
  background:#eef7ff;
  color:#222;
}

/* HEADER */

header{
  background:
  linear-gradient(rgba(0,80,120,0.6),rgba(0,80,120,0.6)),
  url('PXL_20260531_110942057.jpeg');

  background-size:cover;
  background-position:center;
  color:white;
  text-align:center;
  padding:100px 20px;
}

header h1{
  font-size:55px;
  margin-bottom:15px;
}

header p{
  font-size:24px;
}

/* SERVICES */

.services{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(330px,1fr));
  gap:30px;
  padding:50px;
}

.card{
  background:white;
  border-radius:18px;
  overflow:hidden;
  box-shadow:0 6px 20px rgba(0,0,0,0.15);
  transition:0.4s;
}

.card:hover{
  transform:translateY(-10px);
}

.card img{
  width:100%;
  height:340px;

  /* abantu bose bagaragare */
  object-fit:cover;
  object-position:center top;
}

.card-content{
  padding:20px;
}

.card h2{
  color:#0077b6;
  margin-bottom:12px;
  font-size:28px;
}

.card p{
  line-height:1.6;
  margin-bottom:15px;
}

/* VOICE BOX */

.voice-box{
  background:#caf0f8;
  border-left:6px solid #0077b6;
  padding:12px;
  border-radius:10px;
  margin-bottom:12px;
  color:#023e8a;
  font-style:italic;
}

audio{
  width:100%;
}

/* GALLERY */

.gallery{
  background:white;
  padding:50px;
}

.gallery h2{
  text-align:center;
  font-size:40px;
  color:#023e8a;
  margin-bottom:30px;
}

.gallery-images{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
  gap:25px;
}

.gallery-images img{
  width:100%;
  height:280px;

  object-fit:cover;
  object-position:center;

  border-radius:15px;
  box-shadow:0 5px 15px rgba(0,0,0,0.15);

  transition:0.3s;
}

.gallery-images img:hover{
  transform:scale(1.03);
}

/* FOOTER */

footer{
  background:#023e8a;
  color:white;
  text-align:center;
  padding:25px;
  margin-top:20px;
}
</style>
<header>
  <h1 id="main-title"><maquee><i>THE KINSLEY BLAKE HANNER HEATH POST</maquee></h1>
  <p>Quality Healthcare Services For Everyone</p>
</header>
 <!-- SLIDESHOW IMAGES -->
  <div class="slideshow-container">

    <div class="slide active">
      <img src="PXL_20260531_110727508.jpg" alt="Hospital">
    </div>

    <div class="slide">
      <img src="PXL_20260531_111544512.jpeg" alt="Doctor">
    </div>

    <div class="slide">
      <img src="PXL_20260531_110956605.jpg" alt="Medical">
    </div>

    <div class="slide">
      <img src="PXL_20260531_113054411.jpg" alt="Healthcare">
    </div>
<img src="PXL_20260531_111603336.jpg">
  </div>
<body>
<section class="services">

  <!-- Consultation -->
  <div class="card">

    <img src="PXL_20260531_110942057.jpg"
    <div class="card-content">

      <h2>🩺 Consultation</h2>

      <p>
        Muganga ari kwakira umurwayi ndetse bombi bagaragara neza
        bari kuganira ku burwayi bwe.
      </p>

      <div class="voice-box">
        👨‍⚕️ “Humura turakuvura neza kandi urakira vuba.”
      </div>

      <audio controls autoplay loop>
        <source src="doctor-voice.mp3" type="audio/mpeg">
      </audio>

    </div>
  </div>

  <!-- Laboratory -->

  <div class="card">

    <img src="PXL_20260531_111603336.jpg">

    <div class="card-content">

      <h2>🧪 Laboratory</h2>

      <p>
        Muganga muri laboratwari ari gukora ibizamini bya muganga
        kandi abarwayi bagaragara neza.
      </p>

      <div class="voice-box">
        👨‍⚕️ “Tugiye kugupima kugirango tumenye ikibazo ufite.”
      </div>

      <audio controls autoplay loop>
        <source src="lab-voice.mp3" type="audio/mpeg">
      </audio>

    </div>
  </div>

  <!-- Patient Care -->

  <div class="card">

    <img src="PXL_20260531_111603336.jpg">

    <div class="card-content">

      <h2>🛏️ Patient Care</h2>

      <p>
        Umurwayi aryamye ku gitanda agaragara wese
        muganga ari kumushyiramo serumo.
      </p>

      <div class="voice-box">
        👩‍⚕️ “Turimo kugushyiramo serumo kugirango wumve umeze neza.”
      </div>

      <audio controls autoplay loop>
        <source src="serum-voice.mp3" type="audio/mpeg">
      </audio>

    </div>
  </div>

  <!-- Maternity -->

  <div class="card">

    <img src="PXL_20260531_113716227.jpg">

    <div class="card-content">

      <h2>👶 Maternity</h2>

      <p>
        Umugore uri kubyara agaragara neza hamwe na muganga
        urimo kumubyaza mu buryo bwizewe.
      </p>

      <div class="voice-box">
        👩‍⚕️ “Komera mama, umwana ari kuza ameze neza.”
      </div>

      <audio controls autoplay loop>
        <source src="maternity-voice.mp3" type="audio/mpeg">
      </audio>

    </div>
  </div>

  <!-- Emergency -->

  <div class="card">
    

                
                <img src="PXL_20260531_110956605.jpg">
    <div class="card-content">

      <h2>🚑 Emergency</h2>

      <p>
        Ambulance iri gutabara umurwayi urembye kugira ngo
        ahabwe ubuvuzi bwihuse.
      </p>

      <div class="voice-box">
        🚑 “Mwihute mutegure umurwayi, ambulance irahageze.”
      </div>

      <audio controls autoplay loop>
        <source src="ambulance-voice.mp3" type="audio/mpeg">
      </audio>

    </div>
  </div>

  <!-- Reception -->

  <div class="card">

    <img src="3e6b43d5-3ce7-4f30-8d7d-10ff037c3d8a.jpeg">

    <div class="card-content">
      <h2>🏥 Reception</h2>

      <p>
        Umukozi wakira abarwayi ari kuvugana n’umurwayi
        kandi bombi bagaragara neza.
      </p>

      <div class="voice-box">
        👩‍💼 “Murakaza neza kuri THE KINSLEY Health Center.”
      </div>

      <audio controls autoplay loop>
        <source src="reception-voice.mp3" type="audio/mpeg">
      </audio>

    </div>
  </div>

</section>

<!-- GALLERY -->

<section class="gallery">

  <h2>Hospital Gallery</h2>

  <div class="gallery-images">

    <img src="PXL_20260531_111603336.jpg">

    <img src="PXL_20260531_111200062.jpg">

    <img src="PXL_20260531_111212177.jpg">

    <img src="PXL_20260531_113044534.jpg">

    <img src="PXL_20260531_113716227.jpg">

    <img src="PXL_20260531_111459499.jpg">

  </div>

</section>

<footer>
  <p>© 2026 THE KINSLEY BLAKE HANNER HEATH POST </p>
</footer>
<h1>
<div>
  <nav> 
    <a href="#">home></a>
    <a href="#"target="bank"></a>
    <a href="./UUUKNSLEY.html"target="AGEIN">UUUKNSLEY</a>
  </nav>
</div>
</h1>
</body>
</html>

<!DOCTYPE html>
<html lang="rw">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>THE KINSLEY BLAKE HANNER HEATH POST</title>

  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
    }

    body{
      font-family: Arial, sans-serif;
      background:#f4f9ff;
      color:#222;
    }

    header{
      background:linear-gradient(rgba(0,119,182,0.7), rgba(0,119,182,0.7)),
      url('PXL_20260531_110727508.jpeg');
      background-size:cover;
      background-position:center;
      color:white;
      text-align:center;
      padding:80px 20px;
    }

    header h1{
      font-size:50px;
      margin-bottom:15px;
    }

    header p{
      font-size:22px;
    }

    .services{
      display:grid;
      grid-template-columns: repeat(auto-fit, minmax(300px,1fr));
      gap:25px;
      padding:40px;
    }

    .card{
      background:white;
      border-radius:15px;
      overflow:hidden;
      box-shadow:0 4px 12px rgba(0,0,0,0.15);
      transition:0.3s;
    }

    .card:hover{
      transform:translateY(-8px);
    }

    .card img{
      width:100%;
      height:220px;
      object-fit:cover;
    }

    .card-content{
      padding:20px;
    }

    .card h2{
      color:#0077b6;
      margin-bottom:10px;
    }

    .gallery{
      padding:40px;
      background:white;
    }

    .gallery h2{
      text-align:center;
      margin-bottom:25px;
      color:#023e8a;
      font-size:35px;
    }

    .gallery-images{
      display:grid;
      grid-template-columns: repeat(auto-fit, minmax(250px,1fr));
      gap:20px;
    }

    .gallery-images img{
      width:100%;
      height:220px;
      object-fit:cover;
      border-radius:12px;
      box-shadow:0 4px 10px rgba(0,0,0,0.15);
    }

    footer{
      background:#023e8a;
      color:white;
      text-align:center;
      padding:20px;
      margin-top:20px;
    }
  </style>
</head>

<body>

  <header>
    <h1>THE KINSLEY BLAKE HANNER HEATH POST</h1>
    <p>Quality Healthcare Services For Everyone</p>
  </header>

  <section class="services">

    <div class="card">
      <img src="PXL_20260531_110956605.jpg" alt="Consultation">
      <div class="card-content">
        <h2>🩺 Consultation</h2>
        <p>Muganga ari gusuzuma umurwayi no kwakira abakiriya neza muri consultation.</p>
      </div>
    </div>

    <div class="card">
      <img src="PXL_20260531_111603336.jpg" alt="Laboratory">
      <div class="card-content">
        <h2>🧪 Laboratory</h2>
        <p>Abaganga bari muri laboratwari bakira abarwayi kandi bapima indwara zitandukanye.</p>
      </div>
    </div>

    <div class="card">
      <img src="PXL_20260531_111255515.jpg" alt="Maternity">
      <div class="card-content">
        <h2>👶 Maternity</h2>
        <p>Serivisi zo kubyaza neza, umugore ari kubyazwa n’abaganga babizobereyemo.</p>
      </div>
    </div>

    <div class="card">
      <img src="d69d467e-62ab-4e4f-a1bd-81af3f75961b.jpeg" alt="Vaccination">
      <div class="card-content">
        <h2>💉 Vaccination</h2>
        <p>Serivisi zo gukingira abana n’abakuru indwara zitandukanye.</p>
      </div>
    </div>

    <div class="card">
      <img src="PXL_20260531_111544512.jpg" alt="Emergency">
      <div class="card-content">
        <h2>🚑 Emergency</h2>
        <p>Imbangukiragutabara (Ambulance) ije gutwara umurwayi urembye cyane kugira ngo avurwe vuba.</p>
      </div>
    </div>

    <div class="card">
      <img src="3e6b43d5-3ce7-4f30-8d7d-10ff037c3d8a.jpeg" alt="Reception">
      <div class="card-content">
        <h2>🏥 Reception</h2>
        <p>Abaganga n’abakozi bari kwakira abakiriya neza ku ivuriro.</p>
      </div>
    </div>

  </section>

  <section class="gallery">
    <h2>Hospital Gallery</h2>
    <div class="gallery-images">
      <img src="PXL_20260531_110956605.jpg" alt="Doctor">

      <img src="PXL_20260531_110838127.jpg" alt="Patient Care">

      <img src="PXL_20260531_110727508.jpg" alt="Maternity Care">

      <img src="PXL_20260531_111122371.jpg" alt="Ambulance">

      <img src="3e6b43d5-3ce7-4f30-8d7d-10ff037c3d8a.jpeg" alt="Reception">

      <img src="PXL_20260531_111603336.jpg" alt="Laboratory">
<img src="PXL_20260531_111459499.jpg">
    </div>
  </section>

  <footer>
    <p>COPY RIGHT © 2026 THE KINSLEY BLAKE HANNER POST | All Rights Reserved</p>
  </footer>

</body>
