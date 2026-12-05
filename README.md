"""
BATTLE ROYALE 2D (estilo Fortnite, visto de cima) - Pygame

Controles:
  W A S D ........ mover          Shift ........ correr
  Mouse .......... mirar          Botão esquerdo  atirar (segure para rajada)
  1 / 2 / 3 ...... trocar arma    Scroll ....... trocar arma
  R .............. recarregar     Q ou botão direito .. construir parede (10 madeira)
  ESC ............ sair           R (fim de jogo) ..... jogar de novo

Objetivo: ser o último vivo. A zona azul fecha aos poucos: fique dentro dela!
Requer: pip install pygame
"""
import math
import random
import sys

try:
    import pygame
except ImportError:
    print("O Pygame não está instalado.")
    print("Abra o terminal e rode:  pip install pygame\n")
    input("Pressione Enter para sair...")
    sys.exit(1)

LARGURA, ALTURA = 1000, 680
MAPA = 3200
FPS = 60
CELULA = 200
RAIO = 16
N_BOTS = 24
BLOCO = 48
CUSTO_PAREDE = 10
VIDA_PAREDE = 120
BOT_DANO = 0.7
MINI = 150

ARMAS = {
    "Pistola": dict(dano=20, cadencia=0.30, vel=950, espalhamento=0.03, balas=1,
                    pente=12, recarga=1.0, alcance=750, cor=(210, 210, 210)),
    "Escopeta": dict(dano=11, cadencia=0.85, vel=850, espalhamento=0.20, balas=7,
                     pente=5, recarga=1.6, alcance=420, cor=(240, 130, 60)),
    "Rifle": dict(dano=17, cadencia=0.11, vel=1150, espalhamento=0.07, balas=1,
                  pente=30, recarga=1.8, alcance=1000, cor=(110, 130, 255)),
}
ORDEM = ["Pistola", "Escopeta", "Rifle"]

FASES_RAIO = [1500, 1050, 700, 420, 220, 90]
FASES_ESPERA = [40, 30, 25, 20, 15, 10]
FASES_ENCOLHE = [30, 25, 20, 15, 10, 8]
FASES_DANO = [1, 2, 3, 5, 8, 12]

NOMES = ["Shadow", "Nova", "Blaze", "Viper", "Echo", "Zed", "Mako", "Rex", "Luna", "Kira",
         "Ghost", "Titan", "Frost", "Pixel", "Storm", "Ninja", "Cobra", "Hawk", "Rogue",
         "Spark", "Onyx", "Zeus", "Axel", "Drift", "Fenix"]
CORES_BOTS = [(235, 70, 70), (240, 150, 50), (240, 220, 70), (90, 210, 110), (230, 100, 190),
              (170, 110, 240), (60, 200, 200), (200, 200, 200), (255, 120, 120), (150, 230, 70)]

ICONES = {}


def clamp(v, a, b):
    return max(a, min(b, v))


def dist(ax, ay, bx, by):
    return math.hypot(ax - bx, ay - by)


def chave(x, y):
    """Célula (de BLOCO x BLOCO) onde fica uma parede construída."""
    return int((x + BLOCO / 2) // BLOCO), int((y + BLOCO / 2) // BLOCO)


def circulo_toca_rect(x, y, r, rect):
    cx = clamp(x, rect.left, rect.right)
    cy = clamp(y, rect.top, rect.bottom)
    return (x - cx) ** 2 + (y - cy) ** 2 < r * r


def resolver(l, r):
    """Empurra o lutador (círculo) para fora do retângulo."""
    cx = clamp(l.x, r.left, r.right)
    cy = clamp(l.y, r.top, r.bottom)
    dx, dy = l.x - cx, l.y - cy
    d2 = dx * dx + dy * dy
    if d2 >= RAIO * RAIO:
        return
    if d2 > 1e-6:
        d = math.sqrt(d2)
        p = RAIO - d
        l.x += dx / d * p
        l.y += dy / d * p
    else:
        esq, dir_ = l.x - r.left, r.right - l.x
        cima, baixo = l.y - r.top, r.bottom - l.y
        m = min(esq, dir_, cima, baixo)
        if m == esq:
            l.x = r.left - RAIO
        elif m == dir_:
            l.x = r.right + RAIO
        elif m == cima:
            l.y = r.top - RAIO
        else:
            l.y = r.bottom + RAIO


def txt(tela, fonte, s, cor, pos, centro=False, sombra=True):
    img = fonte.render(s, True, cor)
    r = img.get_rect()
    if centro:
        r.center = pos
    else:
        r.topleft = pos
    if sombra:
        sh = fonte.render(s, True, (0, 0, 0))
        tela.blit(sh, r.move(1, 1))
    tela.blit(img, r)


# --------------------------------------------------------------------------- itens
class Item:
    PESOS = [("municao", 28), ("vida", 14), ("escudo", 12), ("madeira", 22),
             ("Pistola", 4), ("Escopeta", 10), ("Rifle", 10)]

    def __init__(self, tipo, x, y):
        self.tipo, self.x, self.y = tipo, x, y
        self.pego = False

    @staticmethod
    def aleatorio(x, y):
        tipos, pesos = zip(*Item.PESOS)
        return Item(random.choices(tipos, pesos)[0], x, y)


def criar_icones():
    fonte = pygame.font.Font(None, 20)
    S = 26
    ic = {}

    s = pygame.Surface((S, S), pygame.SRCALPHA)
    pygame.draw.rect(s, (230, 200, 60), (4, 4, 18, 18), border_radius=3)
    for i in range(3):
        pygame.draw.rect(s, (120, 90, 20), (7 + i * 5, 7, 3, 12))
    ic["municao"] = s

    s = pygame.Surface((S, S), pygame.SRCALPHA)
    pygame.draw.circle(s, (245, 245, 245), (13, 13), 12)
    pygame.draw.rect(s, (220, 40, 40), (11, 5, 4, 16))
    pygame.draw.rect(s, (220, 40, 40), (5, 11, 16, 4))
    ic["vida"] = s

    s = pygame.Surface((S, S), pygame.SRCALPHA)
    pygame.draw.circle(s, (60, 130, 255), (13, 13), 12)
    pygame.draw.circle(s, (170, 210, 255), (13, 13), 7)
    ic["escudo"] = s

    s = pygame.Surface((S, S), pygame.SRCALPHA)
    pygame.draw.rect(s, (150, 100, 50), (3, 6, 20, 14), border_radius=2)
    for i in range(3):
        pygame.draw.line(s, (100, 65, 30), (3, 9 + i * 4), (22, 9 + i * 4), 1)
    ic["madeira"] = s

    for nome, a in ARMAS.items():
        s = pygame.Surface((S, S), pygame.SRCALPHA)
        pygame.draw.rect(s, (30, 30, 40), (1, 1, S - 2, S - 2), border_radius=5)
        pygame.draw.rect(s, a["cor"], (1, 1, S - 2, S - 2), 2, border_radius=5)
        letra = fonte.render(nome[0], True, a["cor"])
        s.blit(letra, letra.get_rect(center=(S // 2, S // 2)))
        ic[nome] = s
    ICONES.update(ic)


# --------------------------------------------------------------------------- mundo
class Parede:
    __slots__ = ("rect", "vida")

    def __init__(self, rect):
        self.rect = rect
        self.vida = VIDA_PAREDE


class Mundo:
    def __init__(self):
        self.grade = {}
        self.casas = []      # chão das casas
        self.muros = []      # paredes das casas
        self.arvores = []
        self.pedras = []
        self.paredes = {}    # paredes construídas: chave -> Parede
        self.itens = []
        self._gerar()

    def _registrar(self, rect):
        for cx in range(int(rect.left // CELULA), int(rect.right // CELULA) + 1):
            for cy in range(int(rect.top // CELULA), int(rect.bottom // CELULA) + 1):
                self.grade.setdefault((cx, cy), []).append(rect)

    def _muro(self, rect):
        self.muros.append(rect)
        self._registrar(rect)

    def _lado(self, x, y, w, h, horizontal, porta):
        if not porta:
            self._muro(pygame.Rect(x, y, w, h))
            return
        folga = 76
        if horizontal:
            g = random.randint(x + 60, x + w - 60)
            self._muro(pygame.Rect(x, y, g - folga // 2 - x, h))
            self._muro(pygame.Rect(g + folga // 2, y, x + w - (g + folga // 2), h))
        else:
            g = random.randint(y + 60, y + h - 60)
            self._muro(pygame.Rect(x, y, w, g - folga // 2 - y))
            self._muro(pygame.Rect(x, g + folga // 2, w, y + h - (g + folga // 2)))

    def _gerar(self):
        T = 22
        tent = 0
        while len(self.casas) < 36 and tent < 600:
            tent += 1
            w, h = random.randint(220, 300), random.randint(180, 240)
            x = random.randint(200, MAPA - 200 - w)
            y = random.randint(200, MAPA - 200 - h)
            r = pygame.Rect(x, y, w, h)
            if any(r.inflate(120, 120).colliderect(c) for c in self.casas):
                continue
            self.casas.append(r)
            portas = random.sample(["cima", "baixo", "esq", "dir"], 2)
            self._lado(x, y, w, T, True, "cima" in portas)
            self._lado(x, y + h - T, w, T, True, "baixo" in portas)
            self._lado(x, y, T, h, False, "esq" in portas)
            self._lado(x + w - T, y, T, h, False, "dir" in portas)
            for _ in range(random.randint(2, 4)):
                self.itens.append(Item.aleatorio(random.uniform(x + T + 18, x + w - T - 18),
                                                 random.uniform(y + T + 18, y + h - T - 18)))
        n = 0
        while n < 140:
            x, y = random.randint(60, MAPA - 60), random.randint(60, MAPA - 60)
            r = pygame.Rect(x - 14, y - 14, 28, 28)
            if any(r.colliderect(c.inflate(40, 40)) for c in self.casas):
                continue
            self.arvores.append(r)
            self._registrar(r)
            n += 1
        n = 0
        while n < 45:
            x, y = random.randint(60, MAPA - 60), random.randint(60, MAPA - 60)
            r = pygame.Rect(x - 22, y - 18, 44, 36)
            if any(r.colliderect(c.inflate(40, 40)) for c in self.casas):
                continue
            self.pedras.append(r)
            self._registrar(r)
            n += 1
        n = 0
        while n < 110:
            x, y = random.uniform(80, MAPA - 80), random.uniform(80, MAPA - 80)
            if self.colide_ponto(x, y) or any(c.inflate(30, 30).collidepoint(x, y) for c in self.casas):
                continue
            self.itens.append(Item.aleatorio(x, y))
            n += 1

    def proximos(self, x, y):
        cx, cy = int(x // CELULA), int(y // CELULA)
        res = []
        for i in (-1, 0, 1):
            for j in (-1, 0, 1):
                res.extend(self.grade.get((cx + i, cy + j), ()))
        return res

    def paredes_perto(self, x, y):
        kx, ky = chave(x, y)
        for i in (-1, 0, 1):
            for j in (-1, 0, 1):
                p = self.paredes.get((kx + i, ky + j))
                if p:
                    yield p.rect

    def colide_ponto(self, x, y):
        for r in self.grade.get((int(x // CELULA), int(y // CELULA)), ()):
            if r.collidepoint(x, y):
                return True
        return False

    def linha_livre(self, x1, y1, x2, y2):
        d = dist(x1, y1, x2, y2)
        passos = int(d // 16) + 1
        for i in range(1, passos):
            t = i / passos
            x, y = x1 + (x2 - x1) * t, y1 + (y2 - y1) * t
            if self.colide_ponto(x, y) or chave(x, y) in self.paredes:
                return False
        return True


# --------------------------------------------------------------------------- bala
class Bala:
    def __init__(self, x, y, ang, vel, dano, alcance, dono):
        self.x, self.y = x, y
        self.vx, self.vy = math.cos(ang) * vel, math.sin(ang) * vel
        self.dano, self.rest, self.dono = dano, alcance, dono
        self.vivo = True

    def atualizar(self, dt, jogo):
        total = math.hypot(self.vx, self.vy) * dt
        passos = max(1, int(total // 8) + 1)
        sx, sy, sd = self.vx * dt / passos, self.vy * dt / passos, total / passos
        mundo = jogo.mundo
        for _ in range(passos):
            self.x += sx
            self.y += sy
            self.rest -= sd
            if self.rest <= 0 or not (0 <= self.x <= MAPA and 0 <= self.y <= MAPA):
                self.vivo = False
                return
            if mundo.colide_ponto(self.x, self.y):
                self.vivo = False
                return
            k = chave(self.x, self.y)
            p = mundo.paredes.get(k)
            if p:
                p.vida -= self.dano
                if p.vida <= 0:
                    del mundo.paredes[k]
                self.vivo = False
                return
            for l in jogo.lutadores:
                if l.vivo and l is not self.dono and \
                        (l.x - self.x) ** 2 + (l.y - self.y) ** 2 <= (RAIO + 2) ** 2:
                    l.sofrer(self.dano, jogo, self.dono)
                    self.vivo = False
                    return


# --------------------------------------------------------------------------- lutador
class Lutador:
    def __init__(self, nome, x, y, cor, humano=False):
        self.nome, self.x, self.y, self.cor, self.humano = nome, x, y, cor, humano
        self.vida, self.escudo = 100.0, 0.0
        self.armas = {"Pistola": ARMAS["Pistola"]["pente"]}
        self.atual = "Pistola"
        self.reserva = 36
        self.madeira = 100 if humano else 0
        self.cooldown = 0.0
        self.recarregando = 0.0
        self.angulo = 0.0
        self.vivo = True
        self.abates = 0
        self.posicao = 0
        self.vel = 250 if humano else 190
        # IA
        self.alvo = None
        self.pensar = random.uniform(0, 0.4)
        self.meta = None
        self.urgente = False
        self.strafe = random.choice((-1, 1))
        self.erro = 0.0
        self.reacao = 0.0
        self.desvio = 0.0
        self.dir_desvio = 0.0
        self.t_parado = 0.0
        self.ult = (x, y)
        self.nome_surf = None

    def arma(self):
        return ARMAS[self.atual]

    def trocar(self, nome):
        if nome in self.armas and nome != self.atual:
            self.atual = nome
            self.recarregando = 0.0
            self.cooldown = max(self.cooldown, 0.25)

    def recarregar(self):
        a = self.arma()
        if self.recarregando <= 0 and self.armas[self.atual] < a["pente"] and self.reserva > 0:
            self.recarregando = a["recarga"]

    def atualizar_tempo(self, dt):
        self.cooldown = max(0.0, self.cooldown - dt)
        if self.recarregando > 0:
            self.recarregando -= dt
            if self.recarregando <= 0:
                a = self.arma()
                usa = min(a["pente"] - self.armas[self.atual], self.reserva)
                self.armas[self.atual] += usa
                self.reserva -= usa
                self.recarregando = 0.0

    def atirar(self, jogo):
        a = self.arma()
        if self.cooldown > 0 or self.recarregando > 0:
            return
        if self.armas[self.atual] <= 0:
            self.recarregar()
            return
        self.armas[self.atual] -= 1
        self.cooldown = a["cadencia"]
        mult = 1.0 if self.humano else BOT_DANO
        for _ in range(a["balas"]):
            ang = self.angulo + random.uniform(-a["espalhamento"], a["espalhamento"])
            jogo.balas.append(Bala(self.x + math.cos(ang) * (RAIO + 4),
                                   self.y + math.sin(ang) * (RAIO + 4),
                                   ang, a["vel"], a["dano"] * mult, a["alcance"], self))

    def sofrer(self, dano, jogo, autor=None, causa="", flash=True):
        if not self.vivo:
            return
        if self.escudo > 0:
            absorve = min(self.escudo, dano)
            self.escudo -= absorve
            dano -= absorve
        self.vida -= dano
        if self.humano and flash:
            jogo.flash = 0.25
        if self.vida <= 0:
            jogo.eliminar(self, autor, causa)

    def mover(self, dx, dy, mundo):
        self.x = clamp(self.x + dx, RAIO, MAPA - RAIO)
        self.y = clamp(self.y + dy, RAIO, MAPA - RAIO)
        for _ in range(2):
            for r in mundo.proximos(self.x, self.y):
                resolver(self, r)
            for r in mundo.paredes_perto(self.x, self.y):
                resolver(self, r)
        self.x = clamp(self.x, RAIO, MAPA - RAIO)
        self.y = clamp(self.y, RAIO, MAPA - RAIO)

    def quer(self, tipo):
        if tipo == "municao":
            return self.reserva < 120
        if tipo == "vida":
            return self.vida < 90
        if tipo == "escudo":
            return self.escudo < 80
        if tipo == "madeira":
            return False
        return tipo not in self.armas or self.reserva < 100

    def coletar(self, item):
        t = item.tipo
        if t == "municao":
            if self.reserva >= 200:
                return False
            self.reserva = min(200, self.reserva + 30)
        elif t == "vida":
            if self.vida >= 100:
                return False
            self.vida = min(100.0, self.vida + 40)
        elif t == "escudo":
            if self.escudo >= 100:
                return False
            self.escudo = min(100.0, self.escudo + 50)
        elif t == "madeira":
            if self.madeira >= 300:
                return False
            self.madeira = min(300, self.madeira + 30)
        else:
            if t in self.armas:
                if self.reserva >= 200:
                    return False
                self.reserva = min(200, self.reserva + ARMAS[t]["pente"] * 2)
            else:
                self.armas[t] = ARMAS[t]["pente"]
                if self.humano:
                    self.atual = t
                    self.recarregando = 0.0
        return True


# --------------------------------------------------------------------------- zona
class Zona:
    def __init__(self):
        self.x = self.y = MAPA / 2
        self.r = 2300.0
        self.fase = 0
        self.estado = "espera"
        self.t = float(FASES_ESPERA[0])
        self.ini = (self.x, self.y, self.r)
        self._novo_alvo()

    @property
    def dano(self):
        return FASES_DANO[min(self.fase, len(FASES_DANO) - 1)]

    @property
    def final(self):
        return self.fase >= len(FASES_RAIO)

    def _novo_alvo(self):
        self.alvo_r = float(FASES_RAIO[min(self.fase, len(FASES_RAIO) - 1)])
        folga = max(0.0, self.r - self.alvo_r)
        ang = random.uniform(0, math.tau)
        d = random.uniform(0, folga * 0.9)
        self.alvo_x = clamp(self.x + math.cos(ang) * d, 200, MAPA - 200)
        self.alvo_y = clamp(self.y + math.sin(ang) * d, 200, MAPA - 200)

    def atualizar(self, dt):
        if self.final:
            return
        self.t -= dt
        if self.estado == "espera":
            if self.t <= 0:
                self.estado = "encolhe"
                self.t = float(FASES_ENCOLHE[self.fase])
                self.ini = (self.x, self.y, self.r)
        else:
            k = 1 - max(0.0, self.t) / FASES_ENCOLHE[self.fase]
            x0, y0, r0 = self.ini
            self.x = x0 + (self.alvo_x - x0) * k
            self.y = y0 + (self.alvo_y - y0) * k
            self.r = r0 + (self.alvo_r - r0) * k
            if self.t <= 0:
                self.x, self.y, self.r = self.alvo_x, self.alvo_y, self.alvo_r
                self.fase += 1
                if not self.final:
                    self.estado = "espera"
                    self.t = float(FASES_ESPERA[self.fase])
                    self._novo_alvo()


# --------------------------------------------------------------------------- jogo
class Jogo:
    def __init__(self):
        self.mundo = Mundo()
        self.zona = Zona()
        self.lutadores, self.balas, self.feed = [], [], []
        self.tempo, self.flash, self.estado = 0.0, 0.0, "jogando"
        nomes = NOMES[:]
        random.shuffle(nomes)
        fonte_nome = pygame.font.Font(None, 18)
        for i in range(N_BOTS + 1):
            x, y = self._posicao_livre()
            if i == 0:
                l = Lutador("Você", x, y, (60, 130, 255), True)
            else:
                l = Lutador(nomes[i - 1], x, y, random.choice(CORES_BOTS))
            l.nome_surf = fonte_nome.render(l.nome, True, (255, 255, 255))
            self.lutadores.append(l)
        self.jogador = self.lutadores[0]
        self.mini = self._criar_mini()
        self._zs = pygame.Surface((LARGURA, ALTURA), pygame.SRCALPHA)

    def _posicao_livre(self):
        for _ in range(100):
            x, y = random.uniform(150, MAPA - 150), random.uniform(150, MAPA - 150)
            if any(circulo_toca_rect(x, y, RAIO + 6, r) for r in self.mundo.proximos(x, y)):
                continue
            if any(dist(x, y, l.x, l.y) < 260 for l in self.lutadores):
                continue
            return x, y
        return random.uniform(300, MAPA - 300), random.uniform(300, MAPA - 300)

    def _criar_mini(self):
        s = pygame.Surface((MINI, MINI))
        s.fill((45, 100, 55))
        k = MINI / MAPA
        for c in self.mundo.casas:
            pygame.draw.rect(s, (190, 165, 130), (c.x * k, c.y * k, max(3, c.w * k), max(3, c.h * k)))
        pygame.draw.rect(s, (230, 230, 230), (0, 0, MINI, MINI), 2)
        return s

    def vivos(self):
        return sum(1 for l in self.lutadores if l.vivo)

    def camera(self):
        j = self.jogador
        return (clamp(j.x - LARGURA / 2, 0, MAPA - LARGURA),
                clamp(j.y - ALTURA / 2, 0, MAPA - ALTURA))

    # ---- eventos
    def eliminar(self, l, autor, causa):
        if not l.vivo:
            return
        l.vivo = False
        restantes = self.vivos()
        l.posicao = restantes + 1
        if autor is not None and autor is not l:
            autor.abates += 1
            msg = f"{autor.nome} eliminou {l.nome}"
        elif causa == "zona":
            msg = f"{l.nome} morreu na tempestade"
        else:
            msg = f"{l.nome} foi eliminado"
        self.feed.append([msg, 5.0])
        for nome in l.armas:
            if nome != "Pistola":
                self.mundo.itens.append(Item(nome, l.x + random.uniform(-22, 22), l.y + random.uniform(-22, 22)))
        self.mundo.itens.append(Item("municao", l.x + random.uniform(-22, 22), l.y + random.uniform(-22, 22)))
        if random.random() < 0.5:
            self.mundo.itens.append(Item(random.choice(["vida", "escudo"]),
                                         l.x + random.uniform(-22, 22), l.y + random.uniform(-22, 22)))
        if l.humano:
            self.estado = "eliminado"
        elif restantes == 1 and self.jogador.vivo:
            self.estado = "vitoria"
            self.jogador.posicao = 1

    def construir(self):
        j = self.jogador
        if not j.vivo or j.madeira < CUSTO_PAREDE:
            return
        px = j.x + math.cos(j.angulo) * 84
        py = j.y + math.sin(j.angulo) * 84
        gx, gy = round(px / BLOCO) * BLOCO, round(py / BLOCO) * BLOCO
        r = pygame.Rect(gx - BLOCO // 2, gy - BLOCO // 2, BLOCO, BLOCO)
        if r.left < 0 or r.top < 0 or r.right > MAPA or r.bottom > MAPA:
            return
        if chave(gx, gy) in self.mundo.paredes:
            return
        if any(r.colliderect(o) for o in self.mundo.proximos(gx, gy)):
            return
        if any(l.vivo and circulo_toca_rect(l.x, l.y, RAIO, r) for l in self.lutadores):
            return
        self.mundo.paredes[chave(gx, gy)] = Parede(r)
        j.madeira -= CUSTO_PAREDE

    def ciclar(self, passo):
        j = self.jogador
        donas = [n for n in ORDEM if n in j.armas]
        if len(donas) > 1 and j.vivo:
            j.trocar(donas[(donas.index(j.atual) + passo) % len(donas)])

    # ---- IA
    def _item_proximo(self, b):
        melhor, md = None, 700.0
        for it in self.mundo.itens:
            d = dist(b.x, b.y, it.x, it.y)
            if d < md and b.quer(it.tipo):
                melhor, md = it, d
        return melhor

    def _ponto_vagar(self, b):
        z = self.zona
        ang, d = random.uniform(0, math.tau), random.uniform(300, 700)
        x = clamp(b.x + math.cos(ang) * d, 100, MAPA - 100)
        y = clamp(b.y + math.sin(ang) * d, 100, MAPA - 100)
        if dist(x, y, z.alvo_x, z.alvo_y) > z.alvo_r:
            x, y = (x + z.alvo_x) / 2, (y + z.alvo_y) / 2
        return x, y

    def _pensar_bot(self, b):
        z = self.zona
        b.pensar = random.uniform(0.25, 0.45)
        b.erro = random.uniform(-0.17, 0.17)
        if random.random() < 0.25:
            b.strafe *= -1
        melhor, md = None, 600.0
        for o in self.lutadores:
            if o is b or not o.vivo:
                continue
            d = dist(b.x, b.y, o.x, o.y)
            if d < md:
                melhor, md = o, d
        cacando = bool(melhor) and not self.mundo.linha_livre(b.x, b.y, melhor.x, melhor.y)
        novo = None if cacando else melhor
        if novo is not None and novo is not b.alvo:
            b.reacao = random.uniform(0.35, 0.8)
        b.alvo = novo
        pref = ["Escopeta", "Rifle", "Pistola"] if (novo and md < 180) else ["Rifle", "Escopeta", "Pistola"]
        for n in pref:
            if n in b.armas and (b.armas[n] > 0 or b.reserva > 0):
                b.trocar(n)
                break
        fora_atual = dist(b.x, b.y, z.x, z.y) > z.r - 60
        fora_alvo = dist(b.x, b.y, z.alvo_x, z.alvo_y) > max(z.alvo_r - 90, 30)
        if not z.final and (fora_atual or (fora_alvo and (z.estado == "encolhe" or z.t < 12))) or \
                (z.final and fora_alvo):
            b.urgente = True
            b.meta = (z.alvo_x + random.uniform(-60, 60), z.alvo_y + random.uniform(-60, 60))
        else:
            b.urgente = False
            if cacando:
                b.meta = (melhor.x, melhor.y)
            elif not b.alvo:
                it = self._item_proximo(b)
                if it:
                    b.meta = (it.x, it.y)
                elif b.meta is None or random.random() < 0.15:
                    b.meta = self._ponto_vagar(b)

    def _atualizar_bot(self, b, dt):
        b.pensar -= dt
        b.reacao = max(0.0, b.reacao - dt)
        b.desvio = max(0.0, b.desvio - dt)
        if b.pensar <= 0:
            self._pensar_bot(b)
        alvo = b.alvo if (b.alvo and b.alvo.vivo) else None
        d = None
        alvo_ang = 0.0
        if alvo:
            d = dist(b.x, b.y, alvo.x, alvo.y)
            alvo_ang = math.atan2(alvo.y - b.y, alvo.x - b.x)
            b.angulo = alvo_ang + b.erro
        mover_ang = None
        if b.urgente and b.meta:
            mover_ang = math.atan2(b.meta[1] - b.y, b.meta[0] - b.x)
        elif alvo:
            ideal = 110 if b.atual == "Escopeta" else 240
            if d < ideal - 50:
                mover_ang = alvo_ang + math.pi
            elif d > ideal + 90:
                mover_ang = alvo_ang
            else:
                mover_ang = alvo_ang + b.strafe * math.pi / 2
        elif b.meta:
            if dist(b.x, b.y, b.meta[0], b.meta[1]) > 30:
                mover_ang = math.atan2(b.meta[1] - b.y, b.meta[0] - b.x)
            else:
                b.meta = None
        if mover_ang is not None:
            if b.desvio > 0:
                mover_ang += b.dir_desvio
            b.mover(math.cos(mover_ang) * b.vel * dt, math.sin(mover_ang) * b.vel * dt, self.mundo)
            if not alvo:
                b.angulo = mover_ang
        b.t_parado += dt
        if b.t_parado >= 0.6:
            if mover_ang is not None and dist(b.x, b.y, b.ult[0], b.ult[1]) < 8 and b.desvio <= 0:
                b.desvio = 0.9
                b.dir_desvio = random.choice((-1.3, 1.3))
            b.ult = (b.x, b.y)
            b.t_parado = 0.0
        if alvo and b.reacao <= 0 and d < b.arma()["alcance"] * 0.85:
            b.atirar(self)
        elif not alvo and b.armas[b.atual] < b.arma()["pente"] // 2:
            b.recarregar()
        b.atualizar_tempo(dt)

    # ---- atualização
    def _atualizar_jogador(self, j, dt):
        teclas = pygame.key.get_pressed()
        dx = int(teclas[pygame.K_d]) - int(teclas[pygame.K_a])
        dy = int(teclas[pygame.K_s]) - int(teclas[pygame.K_w])
        if dx or dy:
            n = math.hypot(dx, dy)
            v = j.vel * (1.45 if (teclas[pygame.K_LSHIFT] or teclas[pygame.K_RSHIFT]) else 1.0)
            j.mover(dx / n * v * dt, dy / n * v * dt, self.mundo)
        cx, cy = self.camera()
        mx, my = pygame.mouse.get_pos()
        j.angulo = math.atan2(my + cy - j.y, mx + cx - j.x)
        if pygame.mouse.get_pressed()[0]:
            j.atirar(self)
        j.atualizar_tempo(dt)

    def atualizar(self, dt):
        self.tempo += dt
        self.flash = max(0.0, self.flash - dt)
        for f in self.feed:
            f[1] -= dt
        self.feed = [f for f in self.feed if f[1] > 0][-5:]
        z = self.zona
        z.atualizar(dt)
        if self.jogador.vivo:
            self._atualizar_jogador(self.jogador, dt)
        for b in self.lutadores:
            if b.vivo and not b.humano:
                self._atualizar_bot(b, dt)
        for b in self.balas:
            b.atualizar(dt, self)
        self.balas = [b for b in self.balas if b.vivo]
        for l in self.lutadores:
            if l.vivo and dist(l.x, l.y, z.x, z.y) > z.r:
                l.sofrer(z.dano * dt, self, None, "zona", flash=False)
        vivos = [l for l in self.lutadores if l.vivo]
        for it in self.mundo.itens:
            for l in vivos:
                if (l.x - it.x) ** 2 + (l.y - it.y) ** 2 < 28 * 28 and (l.humano or l.quer(it.tipo)):
                    if l.coletar(it):
                        it.pego = True
                        break
        self.mundo.itens = [it for it in self.mundo.itens if not it.pego]

    # ---- desenho
    def desenhar(self, tela, fonte, fonte_p, fonte_g):
        if not ICONES:
            criar_icones()
        j, z, m = self.jogador, self.zona, self.mundo
        cx, cy = self.camera()
        vista = pygame.Rect(0, 0, LARGURA, ALTURA)

        tela.fill((25, 40, 30))
        pygame.draw.rect(tela, (70, 150, 80), (-cx, -cy, MAPA, MAPA))
        for g in range(0, MAPA + 1, 200):
            x, y = g - cx, g - cy
            if 0 <= x <= LARGURA:
                pygame.draw.line(tela, (64, 140, 74), (x, 0), (x, ALTURA))
            if 0 <= y <= ALTURA:
                pygame.draw.line(tela, (64, 140, 74), (0, y), (LARGURA, y))

        for c in m.casas:
            r = c.move(-cx, -cy)
            if r.colliderect(vista):
                pygame.draw.rect(tela, (150, 125, 95), r)
        for r in m.muros:
            rr = r.move(-cx, -cy)
            if rr.colliderect(vista):
                pygame.draw.rect(tela, (95, 72, 55), rr)
                pygame.draw.rect(tela, (60, 45, 35), rr, 1)
        for r in m.pedras:
            rr = r.move(-cx, -cy)
            if rr.colliderect(vista):
                pygame.draw.ellipse(tela, (125, 125, 135), rr)
                pygame.draw.ellipse(tela, (85, 85, 95), rr, 2)
        for p in m.paredes.values():
            rr = p.rect.move(-cx, -cy)
            if rr.colliderect(vista):
                k = p.vida / VIDA_PAREDE
                pygame.draw.rect(tela, (int(110 + 60 * k), int(75 + 50 * k), 40), rr)
                pygame.draw.rect(tela, (70, 45, 25), rr, 2)
                pygame.draw.line(tela, (70, 45, 25), rr.midleft, rr.midright, 1)
                pygame.draw.line(tela, (70, 45, 25), rr.midtop, rr.midbottom, 1)

        for it in m.itens:
            x, y = it.x - cx, it.y - cy
            if -20 < x < LARGURA + 20 and -20 < y < ALTURA + 20:
                tela.blit(ICONES[it.tipo], (x - 13, y - 13))

        for b in self.balas:
            x, y = b.x - cx, b.y - cy
            if -30 < x < LARGURA + 30 and -30 < y < ALTURA + 30:
                n = math.hypot(b.vx, b.vy)
                cor = (255, 235, 120) if b.dono.humano else (255, 160, 90)
                pygame.draw.line(tela, cor, (x, y), (x - b.vx / n * 16, y - b.vy / n * 16), 3)

        for l in self.lutadores:
            if not l.vivo:
                continue
            x, y = l.x - cx, l.y - cy
            if not (-40 < x < LARGURA + 40 and -40 < y < ALTURA + 40):
                continue
            fx, fy = x + math.cos(l.angulo) * (RAIO + 12), y + math.sin(l.angulo) * (RAIO + 12)
            pygame.draw.line(tela, (40, 40, 45), (x, y), (fx, fy), 6)
            pygame.draw.circle(tela, l.cor, (int(x), int(y)), RAIO)
            pygame.draw.circle(tela, (255, 255, 255) if l.humano else (20, 20, 25), (int(x), int(y)), RAIO, 2)
            if not l.humano:
                tela.blit(l.nome_surf, l.nome_surf.get_rect(center=(x, y - RAIO - 22)))
                if l.vida < 100 or l.escudo > 0:
                    pygame.draw.rect(tela, (60, 0, 0), (x - 16, y - RAIO - 12, 32, 4))
                    pygame.draw.rect(tela, (90, 220, 90), (x - 16, y - RAIO - 12, 32 * max(0, l.vida) / 100, 4))
                    if l.escudo > 0:
                        pygame.draw.rect(tela, (80, 150, 255), (x - 16, y - RAIO - 17, 32 * l.escudo / 100, 3))

        for r in m.arvores:
            rr = r.move(-cx, -cy)
            if rr.inflate(60, 60).colliderect(vista):
                pygame.draw.rect(tela, (90, 60, 35), rr.inflate(-14, -14))
                pygame.draw.circle(tela, (30, 100, 45), rr.center, 24)
                pygame.draw.circle(tela, (45, 130, 60), (rr.centerx - 5, rr.centery - 5), 14)

        # zona (tempestade)
        zs = self._zs
        zs.fill((200, 40, 200, 80))
        pygame.draw.circle(zs, (0, 0, 0, 0), (int(z.x - cx), int(z.y - cy)), int(z.r))
        tela.blit(zs, (0, 0))
        pygame.draw.circle(tela, (110, 160, 255), (int(z.x - cx), int(z.y - cy)), int(z.r), 4)
        if z.estado == "espera" and not z.final:
            pygame.draw.circle(tela, (255, 255, 255), (int(z.alvo_x - cx), int(z.alvo_y - cy)), int(z.alvo_r), 2)

        if self.flash > 0:
            fl = pygame.Surface((LARGURA, ALTURA), pygame.SRCALPHA)
            fl.fill((255, 0, 0, int(90 * self.flash / 0.25)))
            tela.blit(fl, (0, 0))

        self._hud(tela, fonte, fonte_p, fonte_g)

        mx, my = pygame.mouse.get_pos()
        pygame.draw.circle(tela, (255, 255, 255), (mx, my), 9, 2)
        pygame.draw.circle(tela, (255, 255, 255), (mx, my), 1)

    def _hud(self, tela, fonte, fonte_p, fonte_g):
        j, z = self.jogador, self.zona
        # barras
        pygame.draw.rect(tela, (20, 20, 25), (16, ALTURA - 80, 232, 62), border_radius=6)
        pygame.draw.rect(tela, (60, 60, 70), (24, ALTURA - 72, 216, 18))
        pygame.draw.rect(tela, (80, 150, 255), (24, ALTURA - 72, 216 * max(0, j.escudo) / 100, 18))
        pygame.draw.rect(tela, (60, 60, 70), (24, ALTURA - 46, 216, 18))
        pygame.draw.rect(tela, (90, 220, 90), (24, ALTURA - 46, 216 * max(0, j.vida) / 100, 18))
        txt(tela, fonte_p, f"Escudo {int(j.escudo)}", (255, 255, 255), (30, ALTURA - 70))
        txt(tela, fonte_p, f"Vida {max(0, int(j.vida))}", (255, 255, 255), (30, ALTURA - 44))
        txt(tela, fonte, f"Madeira: {j.madeira}", (230, 190, 120), (16, ALTURA - 104))

        # armas
        for i, n in enumerate(ORDEM):
            x, y = LARGURA // 2 - 175 + i * 118, ALTURA - 76
            tem, ativo = n in j.armas, n == j.atual
            pygame.draw.rect(tela, (20, 20, 28), (x, y, 110, 58), border_radius=6)
            cor = ARMAS[n]["cor"] if ativo else (75, 75, 85)
            pygame.draw.rect(tela, cor, (x, y, 110, 58), 3 if ativo else 1, border_radius=6)
            txt(tela, fonte_p, f"{i + 1}  {n}", cor if tem else (100, 100, 110), (x + 8, y + 7), sombra=False)
            if tem:
                s = f"{j.armas[n]} / {j.reserva}" if ativo else f"{j.armas[n]}"
                txt(tela, fonte, s, (255, 255, 255), (x + 8, y + 28), sombra=False)
            else:
                txt(tela, fonte, "-", (100, 100, 110), (x + 8, y + 28), sombra=False)
        if j.recarregando > 0:
            txt(tela, fonte, "Recarregando...", (255, 230, 120), (LARGURA // 2, ALTURA - 100), centro=True)

        # topo
        txt(tela, fonte, f"Vivos: {self.vivos()}    Abates: {j.abates}", (255, 255, 255), (LARGURA // 2, 18), centro=True)
        if z.final:
            aviso, cor = "Zona final!", (255, 120, 120)
        elif z.estado == "espera":
            aviso, cor = f"Zona fecha em {int(z.t) + 1}s", (200, 220, 255)
        else:
            aviso, cor = "Zona encolhendo!", (255, 150, 150)
        txt(tela, fonte_p, aviso, cor, (LARGURA // 2, 40), centro=True)
        if j.vivo and math.hypot(j.x - z.x, j.y - z.y) > z.r:
            txt(tela, fonte, "FORA DA ZONA!", (255, 90, 90), (LARGURA // 2, 70), centro=True)

        for i, (msg, _) in enumerate(self.feed):
            txt(tela, fonte_p, msg, (255, 255, 255), (12, 12 + i * 18))

        # minimapa
        k = MINI / MAPA
        ox, oy = LARGURA - MINI - 12, 12
        tela.blit(self.mini, (ox, oy))
        tela.set_clip(pygame.Rect(ox, oy, MINI, MINI))
        pygame.draw.circle(tela, (110, 160, 255), (int(ox + z.x * k), int(oy + z.y * k)), max(2, int(z.r * k)), 2)
        if z.estado == "espera" and not z.final:
            pygame.draw.circle(tela, (255, 255, 255), (int(ox + z.alvo_x * k), int(oy + z.alvo_y * k)),
                               max(2, int(z.alvo_r * k)), 1)
        if j.vivo:
            pygame.draw.circle(tela, (255, 60, 60), (int(ox + j.x * k), int(oy + j.y * k)), 4)
        tela.set_clip(None)

        if self.tempo < 25:
            ajuda = ["WASD: mover   Shift: correr", "Mouse: mirar   Clique: atirar",
                     "1/2/3 ou scroll: armas   R: recarregar", "Q ou botão direito: construir parede"]
            for i, s in enumerate(ajuda):
                txt(tela, fonte_p, s, (255, 255, 255), (LARGURA - 290, ALTURA - 150 + i * 18))

        if self.estado != "jogando":
            ov = pygame.Surface((LARGURA, ALTURA), pygame.SRCALPHA)
            ov.fill((0, 0, 0, 150))
            tela.blit(ov, (0, 0))
            if self.estado == "vitoria":
                txt(tela, fonte_g, "VITÓRIA ROYALE!", (255, 215, 60), (LARGURA // 2, ALTURA // 2 - 50), centro=True)
                txt(tela, fonte, f"Você ficou em #1 com {j.abates} abates", (255, 255, 255),
                    (LARGURA // 2, ALTURA // 2 + 10), centro=True)
            else:
                txt(tela, fonte_g, "ELIMINADO", (255, 90, 90), (LARGURA // 2, ALTURA // 2 - 50), centro=True)
                txt(tela, fonte, f"Você ficou em #{j.posicao} com {j.abates} abates", (255, 255, 255),
                    (LARGURA // 2, ALTURA // 2 + 10), centro=True)
            txt(tela, fonte, "Pressione R para jogar de novo  |  ESC para sair", (255, 235, 120),
                (LARGURA // 2, ALTURA // 2 + 50), centro=True)


# --------------------------------------------------------------------------- main
def main():
    pygame.init()
    tela = pygame.display.set_mode((LARGURA, ALTURA))
    pygame.display.set_caption("Battle Royale 2D")
    clock = pygame.time.Clock()
    fonte = pygame.font.Font(None, 26)
    fonte_p = pygame.font.Font(None, 20)
    fonte_g = pygame.font.Font(None, 80)
    pygame.mouse.set_visible(False)
    criar_icones()
    jogo = Jogo()

    while True:
        dt = min(clock.tick(FPS) / 1000, 0.05)
        for ev in pygame.event.get():
            if ev.type == pygame.QUIT or (ev.type == pygame.KEYDOWN and ev.key == pygame.K_ESCAPE):
                pygame.quit()
                sys.exit()
            elif ev.type == pygame.KEYDOWN:
                if ev.key == pygame.K_r:
                    if jogo.estado != "jogando":
                        jogo = Jogo()
                    else:
                        jogo.jogador.recarregar()
                elif ev.key in (pygame.K_1, pygame.K_2, pygame.K_3):
                    jogo.jogador.trocar(ORDEM[ev.key - pygame.K_1])
                elif ev.key == pygame.K_q:
                    jogo.construir()
            elif ev.type == pygame.MOUSEBUTTONDOWN and ev.button == 3:
                jogo.construir()
            elif ev.type == pygame.MOUSEWHEEL:
                jogo.ciclar(-1 if ev.y > 0 else 1)

        jogo.atualizar(dt)
        jogo.desenhar(tela, fonte, fonte_p, fonte_g)
        pygame.display.flip()


if __name__ == "__main__":
    try:
        main()
    except SystemExit:
        raise
    except Exception:
        import traceback
        traceback.print_exc()
        input("\nOcorreu um erro. Copie a mensagem acima e pressione Enter para sair...")
