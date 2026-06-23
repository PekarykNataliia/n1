import tkinter as tk
from tkinter import messagebox
import random

SIZE = 10

SHIP_CONFIG = {
    4: 1,
    3: 2,
    2: 3,
    1: 4
}


class BattleshipGame:
    def __init__(self, root):
        self.root = root
        self.root.title("Battleship")

        
        self.root.attributes("-fullscreen", True)
        self.root.bind("<F11>", self.toggle_fullscreen)
        self.root.bind("<Escape>", self.exit_fullscreen)

        
        self.player_buttons = {}
        self.ai_buttons = {}

        self.player_ships = set()
        self.ai_ships = set()

        self.player_hits = set()
        self.ai_hits = set()

        self.placing = True
        self.orientation = "H"
        self.selected_ship = None

        self.remaining = self.make_ship_list()
        self.game_over = False

        self.player_ship_cells = {}
        self.ai_ship_cells = {}

        self.player_ships_data = {}
        self.ai_ships_data = {}

        self.player_ship_id = 0
        self.ai_ship_id = 0

        
        self.player_ship_hits = {}
        self.ai_ship_hits = {}

        
        self.ai_targets = []
        self.ai_hit_chain = []
        self.ai_direction = None

        
        self.root.grid_rowconfigure(1, weight=1)
        self.root.grid_columnconfigure(0, weight=1)

        self.info = tk.Label(root, text="Choose ship", font=("Arial", 16))
        self.info.grid(row=0, column=0, pady=10)

        self.center = tk.Frame(root)
        self.center.grid(row=1, column=0, sticky="nsew")

        self.center.grid_columnconfigure(0, weight=1)
        self.center.grid_columnconfigure(1, weight=1)

        self.create_controls()
        self.create_boards()
        self.place_ai_ships()

    
    def toggle_fullscreen(self, event=None):
        self.root.attributes("-fullscreen", not self.root.attributes("-fullscreen"))

    def exit_fullscreen(self, event=None):
        self.root.attributes("-fullscreen", False)

    
    def make_ship_list(self):
        ships = []
        for length, count in SHIP_CONFIG.items():
            ships += [length] * count
        return ships

    
    def create_controls(self):
        frame = tk.Frame(self.root)
        frame.grid(row=2, column=0, pady=5)

        tk.Label(frame, text="Ships:", font=("Arial", 12)).pack(side=tk.LEFT)

        for size in [4, 3, 2, 1]:
            tk.Button(frame, text=str(size),
                      command=lambda s=size: self.select_or_toggle(s)).pack(side=tk.LEFT)

    def select_or_toggle(self, size):
        if self.game_over:
            return

        if size not in self.remaining:
            self.info.config(text="0 ships left")
            return

        if self.selected_ship == size:
            self.orientation = "V" if self.orientation == "H" else "H"
        else:
            self.selected_ship = size

        self.info.config(text=f"Ship {self.selected_ship} | {self.orientation}")

    
    def create_boards(self):
        ai_frame = tk.Frame(self.center, bg="#ddd")
        ai_frame.grid(row=0, column=0, padx=10, pady=10)

        tk.Label(ai_frame, text="Opponent", font=("Arial", 14)).pack()

        a_grid = tk.Frame(ai_frame)
        a_grid.pack()

        for x in range(SIZE):
            for y in range(SIZE):
                btn = tk.Button(a_grid, width=2, height=1,
                                command=lambda x=x, y=y: self.player_shot(x, y))
                btn.grid(row=x, column=y)
                self.ai_buttons[(x, y)] = btn

        player_frame = tk.Frame(self.center, bg="#ddd")
        player_frame.grid(row=0, column=1, padx=10, pady=10)

        tk.Label(player_frame, text="You", font=("Arial", 14)).pack()

        p_grid = tk.Frame(player_frame)
        p_grid.pack()

        for x in range(SIZE):
            for y in range(SIZE):
                btn = tk.Button(p_grid, width=2, height=1,
                                command=lambda x=x, y=y: self.place_ship(x, y))
                btn.grid(row=x, column=y)
                self.player_buttons[(x, y)] = btn

    
    def place_ship(self, x, y):
        if self.game_over or not self.placing:
            return

        if self.selected_ship is None:
            return

        if self.selected_ship not in self.remaining:
            return

        L = self.selected_ship

        coords = [(x, y+i) if self.orientation == "H" else (x+i, y) for i in range(L)]

        for cx, cy in coords:
            if cx >= SIZE or cy >= SIZE or (cx, cy) in self.player_ships:
                return

        sid = self.player_ship_id
        self.player_ship_id += 1

        self.player_ships_data[sid] = coords
        self.player_ship_hits[sid] = 0   

        for c in coords:
            self.player_ships.add(c)
            self.player_ship_cells[c] = sid
            self.player_buttons[c].config(bg="gray")

        self.remaining.remove(L)

        if not self.remaining:
            self.placing = False
            self.info.config(text="Fight your opponent")

    
    def place_ai_ships(self):
        for L, cnt in SHIP_CONFIG.items():
            for _ in range(cnt):
                self.random_ship(L)

    def random_ship(self, L):
        while True:
            d = random.choice(["H", "V"])

            if d == "H":
                x = random.randint(0, SIZE-1)
                y = random.randint(0, SIZE-L)
                coords = [(x, y+i) for i in range(L)]
            else:
                x = random.randint(0, SIZE-L)
                y = random.randint(0, SIZE-1)
                coords = [(x+i, y) for i in range(L)]

            if all(c not in self.ai_ships for c in coords):
                sid = self.ai_ship_id
                self.ai_ship_id += 1

                self.ai_ships_data[sid] = coords
                self.ai_ship_hits[sid] = 0   

                for c in coords:
                    self.ai_ships.add(c)
                    self.ai_ship_cells[c] = sid
                return

    
    def player_shot(self, x, y):
        if self.game_over or self.placing:
            return

        if (x, y) in self.ai_hits:
            return

        self.ai_hits.add((x, y))
        btn = self.ai_buttons[(x, y)]

        if (x, y) in self.ai_ships:
            btn.config(text="X", bg="#8B0000")

            sid = self.ai_ship_cells[(x, y)]
            self.ai_ship_hits[sid] += 1

            if self.ai_ship_hits[sid] == len(self.ai_ships_data[sid]):
                self.mark_ai_sunk(sid)

        else:
            btn.config(text="", bg="#A9A9A9")

        if self.check_win(self.ai_ships, self.ai_hits):
            self.end_game(True)
            return

        self.root.after(200, self.ai_turn)

    
    def ai_turn(self):
        if self.game_over:
            return

        if self.ai_targets:
            x, y = self.ai_targets.pop(0)
        else:
            x, y = self.random_free()

        self.player_hits.add((x, y))
        btn = self.player_buttons[(x, y)]

        if (x, y) in self.player_ships:
            btn.config(text="X", bg="#8B0000")

            sid = self.player_ship_cells[(x, y)]
            self.player_ship_hits[sid] += 1

            if self.player_ship_hits[sid] == len(self.player_ships_data[sid]):
                self.mark_player_sunk(sid)

            self.ai_hit_chain.append((x, y))

            if len(self.ai_hit_chain) == 1:
                self.add_targets(x, y)

            if len(self.ai_hit_chain) == 2:
                self.ai_direction = self.get_dir()
                self.extend_line_targets()

            if self.ai_direction:
                self.extend_line_targets()

        else:
            btn.config(text="", bg="#A9A9A9")

        if self.check_win(self.player_ships, self.player_hits):
            self.end_game(False)

    
    def random_free(self):
        while True:
            x = random.randint(0, SIZE-1)
            y = random.randint(0, SIZE-1)
            if (x, y) not in self.player_hits:
                return x, y

    def add_targets(self, x, y):
        for dx, dy in [(1,0),(-1,0),(0,1),(0,-1)]:
            nx, ny = x+dx, y+dy
            if 0 <= nx < SIZE and 0 <= ny < SIZE:
                if (nx, ny) not in self.player_hits:
                    if (nx, ny) not in self.ai_targets:
                        self.ai_targets.append((nx, ny))

    def extend_line_targets(self):
        x, y = self.ai_hit_chain[-1]

        dirs = [(0,1),(0,-1)] if self.ai_direction == "H" else [(1,0),(-1,0)]

        for dx, dy in dirs:
            nx, ny = x+dx, y+dy
            if 0 <= nx < SIZE and 0 <= ny < SIZE:
                if (nx, ny) not in self.player_hits:
                    if (nx, ny) not in self.ai_targets:
                        self.ai_targets.append((nx, ny))

    def get_dir(self):
        (x1,y1),(x2,y2)=self.ai_hit_chain[:2]
        return "H" if x1==x2 else "V"

    
    def mark_player_sunk(self, sid):
        for c in self.player_ships_data[sid]:
            self.player_buttons[c].config(bg="black", fg="white", text="X")

    def mark_ai_sunk(self, sid):
        for c in self.ai_ships_data[sid]:
            self.ai_buttons[c].config(bg="black", fg="white", text="X")

    
    def check_win(self, ships, hits):
        return ships.issubset(hits)

    def end_game(self, win):
        self.game_over = True
        messagebox.showinfo("Result", "Victory" if win else "Defeat")


if __name__ == "__main__":
    root = tk.Tk()
    game = BattleshipGame(root)
    root.mainloop()
