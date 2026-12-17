
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AI Face Studio PRO</title>
<style>
*{box-sizing:border-box}
body{margin:0;padding:20px;background:#101018;color:#fff;font-family:Arial,sans-serif}
main{max-width:850px;margin:auto}
h1{color:#b69aff}
.card{background:#1c1b29;padding:20px;border:1px solid #39354d;border-radius:16px;margin:15px 0}
input,textarea,select{width:100%;padding:13px;margin:10px 0;background:#11111a;color:white;border:1px solid #49445f;border-radius:10px}
textarea{height:110px}
button{padding:12px;margin:5px;border:0;border-radius:10px;background:#8b68ed;color:white;font-weight:bold;cursor:pointer}
#preview{width:100%;max-height:400px;object-fit:contain;border-radius:12px;display:none}
.notice{background:#332a19;color:#f5dfa9;padding:14px;border-radius:10px;font-size:13px;line-height:1.5}
</style>
</head>
<body>
<main>
<h1>✦ AI FACE STUDIO PRO</h1>
<p>Tu estudio de animación facial con inteligencia artificial.</p>

<div class="card">
<h3>1. Subir fotografía</h3>
<input type="file" id="image" accept="image/*">
<img id="preview" alt="Vista previa">
</div>

<div class="card">
<h3>2. Movimiento del personaje</h3>
<textarea id="prompt" placeholder="Describe cómo quieres que se mueva..."></textarea>
<button onclick="add('Parpadea suavemente.')">Parpadear</button>
<button onclick="add('Sonríe naturalmente.')">Sonreír</button>
<button onclick="add('Gira la cabeza hacia la derecha.')">Girar cabeza</button>
<button onclick="add('Mueve la mirada hacia la izquierda.')">Mover mirada</button>
<button onclick="add('Asiente suavemente.')">Asentir</button>
<button onclick="add('Levanta la mano y saluda.')">Saludar</button>
</div>

<div class="card">
<h3>3. Estilo del video</h3>
<select id="style">
<option>Realista y natural</option>
<option>Cinematográfico</option>
<option>Personaje 3D</option>
<option>Animación estilizada</option>
</select>
<button onclick="prepare()">Preparar instrucciones</button>
<button onclick="copyPrompt()">Copiar instrucciones</button>
<p id="status"></p>
</div>

<div class="notice">
Esta versión es una demostración de la plataforma. Para generar videos reales hay que conectar un servicio de inteligencia artificial mediante un servidor seguro.
</div>
</main>

<script>
const image=document.getElementById("image");
const preview=document.getElementById("preview");
const prompt=document.getElementById("prompt");
const status=document.getElementById("status");

image.addEventListener("change",()=>{
const file=image.files[0];
if(!file)return;
if(!file.type.startsWith("image/")){
status.textContent="Selecciona una imagen válida.";
return;
}
preview.src=URL.createObjectURL(file);
preview.style.display="block";
status.textContent="Fotografía cargada.";
});

function add(text){
prompt.value+=(prompt.value?" ":"")+text;
}

function prepare(){
if(!image.files.length){
status.textContent="Primero sube una fotografía.";
return;
}
if(!prompt.value.trim()){
status.textContent="Escribe un movimiento.";
return;
}
status.textContent="Instrucciones preparadas. Falta conectar el motor de IA.";
}

async function copyPrompt(){
if(!prompt.value.trim()){
status.textContent="Escribe una instrucción primero.";
return;
}
const text="Movimiento: "+prompt.value+
"\nEstilo: "+document.getElementById("style").value;
try{
await navigator.clipboard.writeText(text);
status.textContent="Instrucciones copiadas.";
}catch(e){
status.textContent="No se pudo copiar automáticamente.";
}
}
</script>
</body>
</html>
