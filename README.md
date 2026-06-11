# Agrinho-2026
echo "# Agrinho-2026" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/pedrorogero-maker/Agrinho-2026.git
git push -u origin main

function setup() {
  createCanvas(400, 400);
}

function draw() {
  background(220);
}

let plantas = [];
let nuvens = [];
let poeiraTech = [];
let pontuacao = 0;
let tempo = 0;

function setup() {
  createCanvas(600, 600);
  
  // Cria 15 plantas iniciais em estágios aleatórios de crescimento
  for (let i = 0; i < 15; i++) {
    plantas.push({
      x: random(40, 560),
      y: random(390, 540),
      tamanho: random(5, 10), // Começa pequena
      crescida: false
    });
  }
  
  // Gera nuvens no céu
  for (let i = 0; i < 3; i++) {
    nuvens.push({
      x: random(0, width),
      y: random(40, 150),
      velocidade: random(0.2, 0.6),
      tamanho: random(50, 80)
    });
  }

  // Partículas de dados flutuantes (Tech)
  for (let i = 0; i < 15; i++) {
    poeiraTech.push({
      x: random(0, width),
      y: random(350, height),
      velY: random(-0.5, -0.1),
      alpha: random(50, 200)
    });
  }
}

function draw() {
  tempo += 0.003; // Velocidade do ciclo dia/noite
  
  // --- SISTEMA DE DIA E NOITE ---
  let corCeuDia = color(135, 206, 235);
  let corCeuNoite = color(10, 18, 42);
  let transicaoCeu = (sin(tempo) + 1) / 2;
  let corAtualCeu = lerpColor(corCeuNoite, corCeuDia, transicaoCeu);
  background(corAtualCeu);

  // --- NUVENS ---
  noStroke();
  fill(255, 255, 255, transicaoCeu * 200);
  for (let n of nuvens) {
    ellipse(n.x, n.y, n.tamanho, n.tamanho * 0.6);
    ellipse(n.x + 20, n.y + 5, n.tamanho * 0.8, n.tamanho * 0.6);
    n.x += n.velocidade;
    if (n.x > width + 50) n.x = -100;
  }

  // --- MONTANHAS ---
  let corMontanha = lerpColor(color(15, 50, 15), color(46, 125, 50), transicaoCeu);
  fill(corMontanha);
  ellipse(150, 380, 450, 150);
  ellipse(480, 390, 400, 120);

  // --- TERRA ---
  let corTerra = lerpColor(color(45, 30, 15), color(110, 75, 43), transicaoCeu);
  fill(corTerra);
  rect(0, 360, 600, 240);
  
  // Linhas do arado
  stroke(30, 20, 10, 80);
  strokeWeight(3);
  for (let i = -100; i <= 700; i += 100) {
    line(i, height, width/2, 360);
  }
  
  // --- POSIÇÃO DO TRATOR (Limitado à área da terra) ---
  let tratorY = constrain(mouseY, 400, 550);

  // --- LÓGICA DAS PLANTAS (CRESCER E COLHER) ---
  noStroke();
  for (let p of plantas) {
    // Sistema de crescimento automático
    if (!p.crescida) {
      p.tamanho += 0.05; // Cresce um pouquinho a cada frame
      if (p.tamanho >= 25) {
        p.crescida = true; // Pronto para colher!
      }
    }

    // Desenha a planta baseada no tamanho atual
    if (p.crescida) {
      fill(255, 165, 0); // Alimento maduro (ex: Cenoura/Abóbora)
      circle(p.x, p.y + 5, p.tamanho * 0.6);
      fill(76, 175, 80); // Folhas verdes maiores
      ellipse(p.x - 4, p.y, p.tamanho * 0.5, p.tamanho * 0.3);
      ellipse(p.x + 4, p.y, p.tamanho * 0.5, p.tamanho * 0.3);
      
      // LED indicador de "Pronto"
      fill(0, 255, 127);
      circle(p.x, p.y - 8, 4);
    } else {
      // Planta ainda crescendo (brotinho)
      fill(139, 69, 19); // Cor de semente/broto inicial
      circle(p.x, p.y + 5, 4);
      fill(34, 139, 34); // Folha jovem
      ellipse(p.x, p.y, p.tamanho * 0.4, p.tamanho * 0.6);
    }

    // COLISÃO: Verifica se o trator passou por cima da planta pronta
    let distancia = dist(mouseX, tratorY, p.x, p.y);
    if (distancia < 35 && p.crescida) {
      pontuacao += 1; // Ganha ponto!
      // Reseta a planta para uma nova semente em um lugar novo
      p.x = random(40, 560);
      p.y = random(390, 540);
      p.tamanho = 5;
      p.crescida = false;
    }
  }

  // --- POEIRA TECNOLÓGICA ---
  for (let pt of poeiraTech) {
    fill(0, 255, 127, pt.alpha);
    circle(pt.x, pt.y, 3);
    pt.y += pt.velY;
    if (pt.y < 360) {
      pt.y = height;
      pt.x = random(0, width);
    }
  }
  
  // --- FAROL DO TRATOR ---
  if (transicaoCeu < 0.4) {
    fill(255, 255, 200, map(transicaoCeu, 0, 0.4, 140, 0));
    triangle(mouseX, tratorY - 10, mouseX - 120, tratorY + 40, mouseX - 120, tratorY - 60);
  }

  // --- DESENHO DO TRATOR ---
  // Corpo principal
  fill(27, 94, 32); 
  rect(mouseX - 35, tratorY - 25, 70, 40, 5);
  // Cabine
  fill(180, 220, 240, 200);
  rect(mouseX - 15, tratorY - 45, 35, 25, 4);
  // Rodas
  fill(20);
  circle(mouseX - 22, tratorY + 15, 30);
  circle(mouseX + 22, tratorY + 15, 30);
  fill(120);
  circle(mouseX - 22, tratorY + 15, 12);
  circle(mouseX + 22, tratorY + 15, 12);

  // --- INTERFACE HUD DE PLACAR (STYLE PS5) ---
  noFill();
  stroke(0, 255, 127, 150);
  strokeWeight(2);
  rect(20, 20, 560, 560, 20);

  // Painel de informações superior
  noStroke();
  fill(255);
  textSize(22);
  textFont('Trebuchet MS');
  textStyle(BOLD);
  text("SISTEMA DE COLHEITA AGRO", 45, 55);
  
  // Mostrador de Pontos / Alimentos Colhidos
  textSize(16);
  fill(255, 215, 0); // Dourado
  text("ALIMENTOS COLHIDOS: " + pontuacao, 45, 85);
  
  textSize(12);
  textStyle(NORMAL);
  fill(0, 255, 127);
  text("INSTRUÇÃO: Passe o trator pelas plantas com a luz VERDE piscando!", 45, 110);
  
  let statusTempo = transicaoCeu > 0.4 ? "MODO: AUTO-CARGA (DIA)" : "MODO: ILUMINAÇÃO ATIVA (NOITE)";
  fill(180);
  text(statusTempo, 45, 130);
}
