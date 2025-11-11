# neon-storm
Terminal real-time ASCII/ANSI visualizer — fractals + procedural storm, multi-threaded.

## Run
```bash
python3 storm.py

## storm.py (copier tel quel)
```python
#!/usr/bin/env python3
# storm.py — Neon terminal visualizer (single-file, no deps)
# Fun, noisy, multi-threaded ASCII/ANSI "demo".

import sys, math, time, threading, os, signal, random, shutil, tty, termios

# Terminal utilities
cols, rows = shutil.get_terminal_size()
S = [[' ']*cols for _ in range(rows)]
lock = threading.Lock()
running = True
speed = 1.0
palette = [
    "\x1b[38;2;0;255;255m", "\x1b[38;2;0;200;255m", "\x1b[38;2;100;100;255m",
    "\x1b[38;2;200;0;255m", "\x1b[38;2;255;0;200m", "\x1b[38;2;255;100;100m"
]
RESET = "\x1b[0m"

def clear():
    sys.stdout.write("\x1b[2J\x1b[H")

def draw():
    global cols, rows
    while running:
        with lock:
            clear()
            buf = []
            for y in range(rows):
                row = []
                for x in range(cols):
                    row.append(S[y][x])
                buf.append(''.join(row))
            sys.stdout.write("\n".join(buf))
            sys.stdout.flush()
        time.sleep(0.033/speed)

def generate():
    t0 = time.time()
    seed = random.random()*10
    while running:
        now = time.time() - t0
        w = cols; h = rows
        cx = (math.sin(now*0.13+seed)+1)*0.5*w
        cy = (math.cos(now*0.11-seed)+1)*0.5*h
        freq = 0.06 + 0.02*math.sin(now*0.7)
        amp = 6 + 2*math.cos(now*0.3)
        with lock:
            for y in range(h):
                for x in range(w):
                    dx = x - cx
                    dy = y - cy
                    r = math.hypot(dx, dy)
                    v = math.sin(r*freq - now*2.0) + math.sin(dx*0.12+now*1.3)*0.6
                    idx = int((v+1.5)/3.0*len(palette))
                    ch = " .:-=+*#%@"[int((v+1)/2*9)%10]
                    color = palette[max(0, min(len(palette)-1, idx))]
                    S[y][x] = color + ch + RESET
        time.sleep(0.01)

# Keyboard thread (non-blocking)
def kb():
    global running, speed
    fd = sys.stdin.fileno()
    old = termios.tcgetattr(fd)
    tty.setcbreak(fd)
    try:
        while running:
            if is_data():
                c = sys.stdin.read(1)
                if c == 'q':
                    running = False
                elif c == 'w':
                    speed *= 1.2
                elif c == 's':
                    speed /= 1.2
                elif c == 'r':
                    randomize_palette()
                elif c == '\x1b':
                    # arrows
                    rest = sys.stdin.read(2)
                    if rest == '[A':
                        speed *= 1.1
                    elif rest == '[B':
                        speed /= 1.1
    finally:
        termios.tcsetattr(fd, termios.TCSADRAIN, old)

def is_data():
    import select
    return select.select([sys.stdin], [], [], 0) == ([sys.stdin], [], [])

def randomize_palette():
    global palette
    def randcolor():
        r = random.randint(0,255); g = random.randint(0,255); b = random.randint(0,255)
        return f"\x1b[38;2;{r};{g};{b}m"
    palette = [randcolor() for _ in range(6)]

def resize(signum, frame):
    global cols, rows, S
    cols, rows = shutil.get_terminal_size()
    with lock:
        S = [[' ']*cols for _ in range(rows)]

if __name__ == "__main__":
    signal.signal(signal.SIGWINCH, resize)
    t_draw = threading.Thread(target=draw, daemon=True)
    t_gen = threading.Thread(target=generate, daemon=True)
    t_kb = threading.Thread(target=kb, daemon=True)
    t_draw.start(); t_gen.start(); t_kb.start()
    try:
        while running:
            time.sleep(0.1)
    except KeyboardInterrupt:
        running = False
    clear()
    print("bye.")
mkdir neon-storm
cd neon-storm
# créer README.md et storm.py (coller)
git init
git add .
git commit -m "Initial commit — neon-storm demo"
# créer remote + push -> tu remplis l'URL
git remote add origin git@github.com:TON_USER/neon-storm.git
git push -u origin main
