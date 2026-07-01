RunnerEscape/

index.html
style.css
game.js

/assets/
    textures/
    models/
    sounds/
<!DOCTYPE html>
<html lang="en">
<head>

<meta charset="UTF-8">

<title>Runner Escape</title>

<meta name="viewport" content="width=device-width, initial-scale=1">

<link rel="stylesheet" href="style.css">

<script async src="https://unpkg.com/es-module-shims/dist/es-module-shims.js"></script>

<script type="importmap">
{
"imports":{
"three":"https://unpkg.com/three@0.166.1/build/three.module.js"
}
}
</script>

</head>

<body>

<div id="menu">

<h1>RUNNER ESCAPE</h1>

<button id="play">Play</button>

<button id="settings">Settings</button>

</div>

<div id="settingsMenu" class="hidden">

<h2>Settings</h2>

<label>

Volume

<input type="range" value="50">

</label>

<label>

Graphics

<select>

<option>Low</option>

<option selected>Medium</option>

<option>High</option>

</select>

</label>

<button id="back">Back</button>

</div>

<canvas id="game"></canvas>

<script type="module" src="game.js"></script>

</body>
</html>
body{

margin:0;

overflow:hidden;

font-family:Arial;

background:#111;

}

canvas{

display:block;

}

#menu{

position:absolute;

top:50%;

left:50%;

transform:translate(-50%,-50%);

text-align:center;

color:white;

}

button{

padding:15px 40px;

margin:10px;

font-size:22px;

cursor:pointer;

}

.hidden{

display:none;

}
import * as THREE from "three";

const scene=new THREE.Scene();

scene.background=new THREE.Color(0x87ceeb);

const camera=new THREE.PerspectiveCamera(
75,
window.innerWidth/window.innerHeight,
0.1,
1000
);

const renderer=new THREE.WebGLRenderer({
canvas:document.getElementById("game"),
antialias:true
});

renderer.setSize(window.innerWidth,window.innerHeight);

const light=new THREE.DirectionalLight(0xffffff,2);

light.position.set(5,10,5);

scene.add(light);

const ambient=new THREE.AmbientLight(0xffffff,.5);

scene.add(ambient);

const ground=new THREE.Mesh(

new THREE.PlaneGeometry(20,500),

new THREE.MeshStandardMaterial({
color:0x444444
})

);

ground.rotation.x=-Math.PI/2;

scene.add(ground);

const player=new THREE.Mesh(

new THREE.BoxGeometry(1,2,1),

new THREE.MeshStandardMaterial({
color:0x0099ff
})

);

player.position.y=1;

scene.add(player);

const cop=new THREE.Mesh(

new THREE.BoxGeometry(1,2,1),

new THREE.MeshStandardMaterial({
color:0x000066
})

);

cop.position.set(0,1,-5);

scene.add(cop);

camera.position.set(0,5,-10);

camera.lookAt(player.position);

let lane=0;

window.addEventListener("keydown",e=>{

if(e.key=="ArrowLeft") lane=Math.max(-1,lane-1);

if(e.key=="ArrowRight") lane=Math.min(1,lane+1);

});

function obstacle(z){

const cube=new THREE.Mesh(

new THREE.BoxGeometry(1,2,1),

new THREE.MeshStandardMaterial({
color:0xff0000
})

);

cube.position.set(

(Math.floor(Math.random()*3)-1)*3,

1,

z

);

scene.add(cube);

return cube;

}

const obstacles=[];

for(let i=0;i<30;i++){

obstacles.push(obstacle(i*20));

}

function animate(){

requestAnimationFrame(animate);

player.position.x+=(lane*3-player.position.x)*0.15;

player.position.z+=0.4;

cop.position.z+=(player.position.z-5-cop.position.z)*0.03;

camera.position.z=player.position.z-10;

camera.lookAt(player.position);

for(const o of obstacles){

if(o.position.z<player.position.z-10){

o.position.z+=600;

o.position.x=(Math.floor(Math.random()*3)-1)*3;

}

}

renderer.render(scene,camera);

}

animate();

document.getElementById("play").onclick=()=>{

document.getElementById("menu").style.display="none";

};

document.getElementById("settings").onclick=()=>{

document.getElementById("menu").classList.add("hidden");

document.getElementById("settingsMenu").classList.remove("hidden");

};

document.getElementById("back").onclick=()=>{

document.getElementById("settingsMenu").classList.add("hidden");

document.getElementById("menu").classList.remove("hidden");

};
