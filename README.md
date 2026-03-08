<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MovieBoss</title>
<style>
    body{ font-family: Arial, sans-serif; background:#f4f4f4; padding:10px;}
    header{ text-align:center;}
    nav button{ padding:10px 15px; margin:5px; cursor:pointer;}
    .page{ margin-top:20px;}
    .hide{ display:none;}
    .videoCard{ background:#fff; padding:10px; margin:5px; border-radius:6px;}
    .videoCard img{ width:100%; height:150px; object-fit:cover;}
    .videoCard button{ margin:5px; padding:5px; cursor:pointer;}
    #uploadSec input, #uploadSec select{ margin:5px; padding:5px; width:200px;}
</style>
</head>
<body>

<header>
    <h1>MovieBoss 📽️</h1>
    <nav>
        <button onclick="showPage('home')">Home</button>
        <button onclick="showPage('short')">Short</button>
        <button onclick="showPage('natok')">Natok</button>
        <button onclick="showPage('movie')">Movie</button>
    </nav>
</header>

<section id="home" class="page">
    <h2>All Videos</h2>
    <input type="text" id="searchHome" placeholder="Search Home..." oninput="searchVideos('home')">
    <div id="homeList" class="videoList"></div>
</section>

<section id="short" class="page hide">
    <h2>Short Videos</h2>
    <input type="text" id="searchShort" placeholder="Search Short..." oninput="searchVideos('short')">
    <div id="shortList" class="videoList"></div>
</section>

<section id="natok" class="page hide">
    <h2>Natok Videos</h2>
    <input type="text" id="searchNatok" placeholder="Search Natok..." oninput="searchVideos('natok')">
    <div id="natokList" class="videoList"></div>
</section>

<section id="movie" class="page hide">
    <h2>Movie Videos</h2>
    <input type="text" id="searchMovie" placeholder="Search Movie..." oninput="searchVideos('movie')">
    <div id="movieList" class="videoList"></div>
</section>

<hr>

<section id="uploadSec">
    <h2>Upload Video</h2>
    <input type="text" id="vText" placeholder="Video Text">
    <input type="text" id="vLink" placeholder="Video Drive/YT Link">
    <input type="text" id="vImg" placeholder="Thumbnail Image Link">
    <select id="vCat">
        <option value="home">Home</option>
        <option value="short">Short</option>
        <option value="natok">Natok</option>
        <option value="movie">Movie</option>
    </select>
    <button onclick="uploadVideo()">UPLOAD</button>
</section>

<!-- Firebase SDK -->
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore.js"></script>

<script>
    // Firebase Configuration - নিজের project config বসাও
    const firebaseConfig = {
        apiKey: "YOUR_APIKEY",
        authDomain: "YOURAUTHDOMAIN",
        projectId: "YOURPROJECTID",
        storageBucket: "YOURSTORAGE",
        messagingSenderId: "YOURMSGID",
        appId: "YOURAPPID"
    };

    firebase.initializeApp(firebaseConfig);
    const db = firebase.firestore();

    let allVideos = [];

    function showPage(p){
        document.querySelectorAll('.page').forEach(pg => pg.classList.add('hide'));
        document.getElementById(p).classList.remove('hide');
    }

    function uploadVideo(){
        let vText = document.getElementById('vText').value;
        let vLink = document.getElementById('vLink').value;
        let vImg  = document.getElementById('vImg').value;
        let vCat  = document.getElementById('vCat').value;

        if(!vText || !vLink || !vImg){ alert("সব ফিল্ড পূরণ করো"); return;}

        db.collection("videos").add({
            text: vText,
            link: vLink,
            img: vImg,
            cat: vCat
        }).then(()=>{
            alert("Uploaded Successfully!");
            loadVideos();
            document.getElementById('vText').value="";
            document.getElementById('vLink').value="";
            document.getElementById('vImg').value="";
        });
    }

    function loadVideos(){
        db.collection("videos").get().then((snap)=>{
            allVideos = [];
            snap.forEach(doc=>{
                let data = doc.data();
                data.id = doc.id;
                allVideos.push(data);
            });
            displayVideos();
        });
    }

    function displayVideos(){
        let homeArray = [], shortArray = [], natokArray = [], movieArray = [];

        allVideos.forEach(v=>{
            let html = `
            <div class="videoCard">
                <img src="${v.img}">
                <h4>${v.text}</h4>
                <iframe width="100%" height="150" src="${v.link}" frameborder="0" allowfullscreen></iframe><br>
                <button onclick="editVideo('${v.id}')">Edit</button>
                <button onclick="deleteVideo('${v.id}')">Delete</button>
            </div>
            `;
            homeArray.push(html);
            if(v.cat=="short") shortArray.push(html);
            if(v.cat=="natok") natokArray.push(html);
            if(v.cat=="movie") movieArray.push(html);
        });

        document.getElementById("homeList").innerHTML = homeArray.join('');
        document.getElementById("shortList").innerHTML = shortArray.join('');
        document.getElementById("natokList").innerHTML = natokArray.join('');
        document.getElementById("movieList").innerHTML = movieArray.join('');
    }

    function editVideo(id){
        let newText = prompt("নতুন ভিডিও নাম লিখুন:");
        if(newText){
            db.collection("videos").doc(id).update({ text: newText })
            .then(()=> loadVideos());
        }
    }

    function deleteVideo(id){
        if(confirm("আপনি কি নিশ্চিত এই ভিডিও ডিলেট করতে চান?")){
            db.collection("videos").doc(id).delete().then(()=> loadVideos());
        }
    }

    function searchVideos(page){
        let val = document.getElementById("search"+capitalize(page)).value.toLowerCase();
        document.getElementById(page+"List").innerHTML = allVideos
            .filter(v => (v.cat==page || page=='home') && v.text.toLowerCase().includes(val))
            .map(v=>`
            <div class="videoCard">
                <img src="${v.img}">
                <h4>${v.text}</h4>
                <iframe width="100%" height="150" src="${v.link}" frameborder="0" allowfullscreen></iframe>
            </div>
            `).join('');
    }

    function capitalize(s){ return s.charAt(0).toUpperCase()+s.slice(1); }

    loadVideos();
</script>

</body>
</html>
