<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <title>Math Rush 6</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.9.0/p5.min.js"></script>
  <style>
    body { margin: 0; background: #111; color: white; font-family: Arial; }
  </style>
</head>
<body>

<script>
let questions = [
  { q: "Hangisi asal sayıdır?", a: ["21","29","39","49"], c: 1 },
  { q: "12 ve 18'in EBOB'u kaçtır?", a: ["3","6","9","12"], c: 1 },
  { q: "6 ve 8'in EKOK'u kaçtır?", a: ["24","12","16","48"], c: 0 },
  { q: "1/2 + 1/4 = ?", a: ["2/4","3/4","1","4/6"], c: 1 },
  { q: "24 kız, 18 erkek. En büyük eşit grup?", a: ["3","6","12","42"], c: 1 }
];

let i=0, score=0, lives=3, time=15, correct=0, wrong=0;
let timer;

function speak(t){
  let u=new SpeechSynthesisUtterance(t);
  u.lang="tr-TR";
  speechSynthesis.cancel();
  speechSynthesis.speak(u);
}

function setup(){
  createCanvas(windowWidth, windowHeight);
  textAlign(CENTER,CENTER);
  startTimer();
}

function startTimer(){
  clearInterval(timer);
  time=15;
  timer=setInterval(()=>{
    time--;
    if(time===5) speak("Dikkat");
    if(time<=0) lose();
  },1000);
}

function draw(){
  background(20);
  fill(255);
  textSize(16);
  text(`❤️ ${lives}  ⏱️ ${time}  ✔️ ${correct}  ❌ ${wrong}`, width/2,30);
  textSize(22);
  text(questions[i].q, width/2,100);

  for(let k=0;k<4;k++){
    let y=160+k*70;
    fill(50);
    rect(width/2-140,y,280,50,10);
    fill(255);
    text(questions[i].a[k], width/2, y+25);
  }
}

function mousePressed(){
  for(let k=0;k<4;k++){
    let y=160+k*70;
    if(mouseX>width/2-140 && mouseX<width/2+140 &&
       mouseY>y && mouseY<y+50){
      if(k===questions[i].c) win();
      else lose();
    }
  }
}

function win(){
  speak("Doğru");
  score+=10; correct++;
  next();
}

function lose(){
  speak("Yanlış");
  wrong++; lives--;
  if(lives===0){
    alert(`Bitti!\nDoğru: ${correct}\nYanlış: ${wrong}`);
    location.reload();
  } else next();
}

function next(){
  i=(i+1)%questions.length;
  startTimer();
}
</script>

</body>
</html>
