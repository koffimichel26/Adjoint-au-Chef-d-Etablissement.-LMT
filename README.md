# Adjoint-au-Chef-d-Etablissement.-LMT
Mon outil de gestion quotidien

<html lang="fr">

<head>

<meta charset="UTF-8">
<title>Logiciel de l'ACE</title>

<style>

body{
font-family:Arial;
background:#f2f4f7;
margin:0;
}

header{
background:#1e3799;
color:white;
text-align:center;
padding:15px;
}

.container{
padding:20px;
}

.card{
background:white;
padding:15px;
margin-bottom:20px;
border-radius:8px;
box-shadow:0 0 6px rgba(0,0,0,0.2);
}

table{
width:100%;
border-collapse:collapse;
margin-top:10px;
}

th,td{
border:1px solid #ddd;
padding:8px;
text-align:center;
}

th{
background:#1e3799;
color:white;
}

input{
padding:6px;
margin:4px;
}

button{
padding:8px;
background:#27ae60;
border:none;
color:white;
cursor:pointer;
border-radius:5px;
}

</style>

<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>

</head>

<body>

<header>

<h2>LYCEE MODERNE DE TREICHVILLE</h2>
<h3>Tableau de Bord du Censeur</h3>
<p>Année scolaire 2025 - 2026</p>

</header>

<div class="container">

<!-- VISITES DE CLASSES -->

<div class="card">

<h3>Programmation des visites de classes</h3>

<input type="date" id="dateVisite">
<input type="text" id="classeVisite" placeholder="Classe">
<input type="text" id="profVisite" placeholder="Professeur">

<button onclick="ajouterVisite()">Ajouter</button>

<table id="tableVisite">

<tr>
<th>Date</th>
<th>Classe</th>
<th>Professeur</th>
</tr>

</table>

</div>

<!-- ABSENCES PROF -->

<div class="card">

<h3>Point journalier des absences des professeurs</h3>

<input type="date" id="dateAbs">
<input type="text" id="profAbs" placeholder="Professeur">
<input type="text" id="motifAbs" placeholder="Motif">
<input type="text" id="telProf" placeholder="Téléphone">

<button onclick="ajouterAbs()">Ajouter</button>

<table id="tableAbs">

<tr>
<th>Date</th>
<th>Professeur</th>
<th>Motif</th>
<th>Convocation</th>
</tr>

</table>

</div>

<!-- DEVOIRS SURVEILLES -->

<div class="card">

<h3>Organisation des devoirs surveillés de niveau</h3>

<input type="date" id="dateDev">
<input type="text" id="niveauDev" placeholder="Niveau">
<input type="text" id="matiereDev" placeholder="Matière">

<button onclick="ajouterDev()">Ajouter</button>

<table id="tableDev">

<tr>
<th>Date</th>
<th>Niveau</th>
<th>Matière</th>
</tr>

</table>

</div>

<!-- STATISTIQUES -->

<div class="card">

<h3>Statistiques des absences professeurs</h3>

<canvas id="graphAbs"></canvas>

</div>

<!-- RAPPORT PDF -->

<div class="card">

<h3>Rapport mensuel du censeur</h3>

<input type="text" id="nomCenseur" placeholder="Nom du Censeur">

<button onclick="genererPDF()">Générer Rapport PDF</button>

</div>

</div>

<script>

let nbAbs=0

function ajouterVisite(){

let table=document.getElementById("tableVisite")

let row=table.insertRow()

row.insertCell(0).innerHTML=document.getElementById("dateVisite").value
row.insertCell(1).innerHTML=document.getElementById("classeVisite").value
row.insertCell(2).innerHTML=document.getElementById("profVisite").value

}

function ajouterAbs(){

let date=document.getElementById("dateAbs").value
let prof=document.getElementById("profAbs").value
let motif=document.getElementById("motifAbs").value
let tel=document.getElementById("telProf").value

let table=document.getElementById("tableAbs")

let row=table.insertRow()

row.insertCell(0).innerHTML=date
row.insertCell(1).innerHTML=prof
row.insertCell(2).innerHTML=motif

row.insertCell(3).innerHTML="<button onclick='whatsapp(\""+tel+"\",\""+prof+"\")'>WhatsApp</button>"

nbAbs++

updateGraph()

}

function whatsapp(tel,prof){

let message="Bonjour "+prof+" vous êtes convoqué par le censeur du Lycée Moderne de Treichville suite à votre absence."

window.open("https://wa.me/"+tel+"?text="+encodeURIComponent(message))

}

function ajouterDev(){

let table=document.getElementById("tableDev")

let row=table.insertRow()

row.insertCell(0).innerHTML=document.getElementById("dateDev").value
row.insertCell(1).innerHTML=document.getElementById("niveauDev").value
row.insertCell(2).innerHTML=document.getElementById("matiereDev").value

}

function genererPDF(){

const { jsPDF } = window.jspdf

let doc=new jsPDF()

let nom=document.getElementById("nomCenseur").value

doc.setFontSize(16)
doc.text("LYCEE MODERNE DE TREICHVILLE",20,20)

doc.setFontSize(12)
doc.text("Rapport Mensuel du Censeur",20,30)

doc.text("Année scolaire : 2025 - 2026",20,40)

doc.text("Censeur : "+nom,20,50)

doc.text("Date du rapport : "+new Date().toLocaleDateString(),20,60)

doc.text("Absences enregistrées : "+nbAbs,20,80)

doc.save("rapport_censeur_2025_2026.pdf")

}

let graph

function updateGraph(){

let ctx=document.getElementById("graphAbs")

if(graph) graph.destroy()

graph=new Chart(ctx,{
type:"bar",
data:{
labels:["Absences Professeurs"],
datasets:[{
label:"Nombre",
data:[nbAbs]
}]
}
})

}

</script>

</body>

</html>
