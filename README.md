import tkinter as tk
from tkinter import ttk
from PIL import Image, ImageTk
import os
import pygame
import json
from datetime import datetime  

'''
ttk is themed tkinter, gives better looking widgets.
PIL (Pillow) is for image handling.
Pygame is for music playback.
JSON is for data persistence and management.
'''

class StarApp:
    def __init__(self, root):
        self.root = root
        self.stars = []  # List to store all created stars
        self.star_selected = None
#--------------------------music---------------------------
        pygame.mixer.init()
        script_dir = os.path.dirname(__file__)
        music_path = os.path.join(script_dir, "cherish.mp3")
        self.play_music(music_path)
        print("Looking for music at:", music_path)

        # --------------------------saving stars---------------------------
        self.data_file = "stars_data.json"
        self.load_stars_data()  # for loading saved stars
#--------------------------GUI setup---------------------------
        self.star_gui()
#--------------------------music functions (intentionally not working for now)---------------------------
    def play_music(self, file_path):
        """Play background music with error handling"""
        try:
            pygame.mixer.music.load(file_path)
            pygame.mixer.music.set_volume(0.3)  # Adjust volume so it's not too loud
            pygame.mixer.music.play(-1)  # Loop forever
        except Exception as e:
            print(f"⚠️ Could not play music: {e}")
#---------------------------------------------------------------------------------------------
    def star_gui(self):
        #Set up the main window and layout
        self.root.title("StarLab2D")
        self.root.geometry("800x600")
        self.root.configure(bg="#201e25")

        # Main container frame
        mainframe = tk.Frame(self.root, bg="#201e25")
        mainframe.pack(fill=tk.BOTH, expand=True, padx=10, pady=10)

        # Awesome title label
        title_label = tk.Label(
            mainframe,
            text="Star Lab 2d :D",
            font=("Bitmgothic", 40, "bold"),
            bg="#201e25",
            fg="#b5a7d9"
        )
        title_label.pack(pady=20)
#--------------------------notebook---------------------------------
        # Notebook style for tabs
        style = ttk.Style()
        style.theme_use('default')
        style.configure('TNotebook', background='#201e25', borderwidth=0)
        style.configure('TNotebook.Tab', background='#3b3047', foreground='#b5a7d9')
        style.map('TNotebook.Tab',
                  background=[('selected', '#b5a7d9')],
                  foreground=[('selected', '#201e25')])

        # Create notebook for tabs
        notebook = ttk.Notebook(mainframe)
        notebook.pack(fill=tk.BOTH, expand=True)

        # Create all the tabs
        home_tab = self.hometab(notebook)
        self.star_tab = self.createstartab(notebook)
        self.file_tab = self.createfiletab(notebook)

        # Add tabs to notebook
        notebook.add(home_tab, text="Home")
        notebook.add(self.star_tab, text="Star Lab")
        notebook.add(self.file_tab, text="File Cabinet")

        self.notebook = notebook 
#--------------------------supernova---------------------------------------
        # Load supernova image for explosion animation
        script_dir = os.path.dirname(__file__)
        supernova_path = os.path.join(script_dir, "supernova.png")
        try:
            self.supernova_image = Image.open(supernova_path)
            self.supernova_photo = ImageTk.PhotoImage(self.supernova_image)
        except FileNotFoundError:
            self.supernova_photo = None
            print("⚠️ supernova.png not found! Make sure it's in the same folder as the script.")
#------------------------------------------------------------------------------
    def hometab(self, parent):
        #Create the home tab with welcome message and navigation buttons
        tab = tk.Frame(parent, bg="#201e25", relief=tk.RAISED, borderwidth=2)

        #----------------------------------background of the home tab------------------------
        try:
            script_dir = os.path.dirname(__file__)
            image_path = os.path.join(script_dir, "star.jpg")
            self.original_bg_image = Image.open(image_path)
        except FileNotFoundError:
            print("⚠️ star.jpg not found! Make sure it's in the same folder as the script.")
            self.original_bg_image = None

        # Background label for the image
        self.bg_label = tk.Label(tab)
        self.bg_label.place(x=0, y=0, relwidth=1, relheight=1)

        # Function to resize background when window changes size
        def resize_bg(event):
            if self.original_bg_image:
                resized = self.original_bg_image.resize((event.width, event.height))
                self.bg_photo = ImageTk.PhotoImage(resized)
                self.bg_label.config(image=self.bg_photo)

        tab.bind("<Configure>", resize_bg)

        #-------------------------------------------------------------------------------------
        label = tk.LabelFrame(tab, text="WELCOME TO STARLAB 2D! :D",
                            font=("BitMGothic", 12), bg="#201e25", fg="#b5a7d9")
        label.pack(fill=tk.X, padx=10, pady=10)

        #---------------------------welcome text-----------------------
        self.info_text = (
            "This application allows you to create and simulate different types of stars.\n\n"
            "Use the 'Star Lab' tab to create and customize stars.\n"
            "Use the 'File Cabinet' tab to save and manage your created stars.\n\n"
            "Enjoy exploring the universe!"
        )

        self.info_label = tk.Label(
            tab, text="", bg="#13182e", fg="white",
            font=("Timetwist", 12), justify=tk.LEFT, wraplength=760
        )
        self.info_label.pack(padx=20, pady=20)

        # Start the typewriter animation
        self.root.after(500, lambda: self.animate_text(0))

        # Educational facts that cycle every 5 seconds
        self.fact_label = tk.Label(tab, text="", bg="#13182e", fg="yellow", 
                                  font=("Timetwist", 10), wraplength=400)
        self.fact_label.pack(pady=10)
        self.current_fact = 0
        self.rotate_facts()

        #---------------------------------------Navigation buttons to other tabs---------------------------------
        tk.Button(
            tab, text="Go to Star Lab", bg="#5b5079", fg="white",
            font=("Bitmgothic", 12, "bold"),
            command=lambda: parent.select(self.star_tab)
        ).pack(pady=5)

        tk.Button(
            tab, text="Go to File Cabinet", bg="#5b5079", fg="white",
            font=("Bitmgothic", 12, "bold"),
            command=lambda: parent.select(self.file_tab)
        ).pack(pady=5)
#------------------------------------------------------------------------------------------
        return tab
#--------------------------welcome text animation and facts rotation---------------------------------
    def animate_text(self, index):
        """Cool typewriter effect for the welcome text"""
        if hasattr(self, 'info_label') and self.info_label:
            if index <= len(self.info_text):
                self.info_label.config(text=self.info_text[:index])
                self.root.after(18, self.animate_text, index + 1)

    def rotate_facts(self):
        """Cycle through fun astronomy facts on the home screen"""
        facts = [
            "Red Dwarfs can live for trillions of years!",
            "Our Sun will become a Red Giant in about 5 billion years.",
            "Neutron stars rotate up to hundreds of times per second.",
            "The largest stars can be 1,000 times bigger than our Sun.",
            "White Dwarfs are about the size of Earth but contain Sun-like mass."
        ]
        
        if hasattr(self, 'fact_label') and self.fact_label:
            self.fact_label.config(text=facts[self.current_fact])
            self.current_fact = (self.current_fact + 1) % len(facts)
            self.root.after(5000, self.rotate_facts)  # Change fact every 5 seconds
#---------------------------------------------------------------------------------------------------------------
    def createfiletab(self, parent):
#--------------------Create the file cabinet tab for managing saved stars.----------------------------
        tab = tk.Frame(parent, bg="#201e25", relief=tk.RAISED, borderwidth=2)
        topframe = tk.Frame(tab, bg="#201e25")
        topframe.pack(fill=tk.X, padx=10, pady=10)

        # Star input section
        label = tk.LabelFrame(topframe, text="STAR LAB", bg="#201e25", fg="#b5a7d9")
        label.pack(fill=tk.X, padx=10, pady=10)
        
        tk.Label(topframe, text="Star Name:", bg="#baaddf").pack(anchor=tk.W, padx=5)
        self.name_entry = tk.Entry(topframe, font=("Timtwist", 11), bg="#3C3451")
        self.name_entry.pack(fill=tk.X, padx=5, pady=2)

        tk.Label(tab, text="Star Type:", bg="#baaddf").pack(anchor=tk.W, padx=5)
        self.type_entry = ttk.Combobox(tab, font=("Timetwist", 11),
            values=["Red Dwarf", "Yellow Dwarf", "Blue Giant", "White Dwarf", "Neutron Star"])
        self.type_entry.pack(fill=tk.X, padx=5, pady=2)

        # Save button
        tk.Button(tab, text="Save Star", bg="#5b5079", fg='white',
                  font=("Bitmgothic", 10, "bold"), command=self.save_current_star).pack(fill=tk.X, padx=5, pady=10)

#-------------------List of saved stars with scrollbar---------------------------------------------------------
        list_frame = tk.LabelFrame(tab, text="Stars", font=('Bitmgothic', 10, 'bold'), bg='#baaddf')
        list_frame.pack(fill=tk.BOTH, expand=True, padx=10, pady=(0,10))

        list_container = tk.Frame(list_frame, bg='#baaddf')
        list_container.pack(fill=tk.BOTH, expand=True, padx=5, pady=5)

        scrollbar = tk.Scrollbar(list_container)
        scrollbar.pack(side=tk.RIGHT, fill=tk.Y)

        self.star_listbox = tk.Listbox(list_container, yscrollcommand=scrollbar.set,
                                       font=("Timetwist", 10), bg="#d1c7ea")
        self.star_listbox.pack(side=tk.LEFT, fill=tk.BOTH, expand=True)
        scrollbar.config(command=self.star_listbox.yview)

        # Bind selection event to load stars
        self.star_listbox.bind("<<ListboxSelect>>", self.load_star)
#------------------------------------------------------------------------------------------

#-----------------Right panel for star details display-----------------------------------
        right_panel = tk.Frame(tab, bg="#baaddf", relief=tk.RAISED, borderwidth=2)
        right_panel.pack(side=tk.RIGHT, fill=tk.Y, padx=10)

        display_frame = tk.LabelFrame(right_panel, text="Star Details",
                                      font=("Bitmgothic", 12, "bold"), bg="#baaddf")
        display_frame.pack(fill=tk.X, padx=10, pady=10)

        self.star_image_label = tk.Label(display_frame, text="(Star Image Here)",
                                         font=('courier', 12), bg="#baaddf", width=20, height=10)
        self.star_image_label.pack(pady=10, padx=10)

        return tab
#-----------------------------------------------------------------------------------------
    def createstartab(self, parent):
        #where the real fun is
        tab = tk.Frame(parent, bg="#201e25", relief=tk.RAISED, borderwidth=2)
            
#----------------------star database---------------------------------
        self.star_types = {
            "Red Dwarf": {"color": "#e08378", "size": 40, "mass": 0.1, "temperature": 3000, 
                        "luminosity": 0.001, "lifespan": "100B+ years", "spectral": "M", 
                        "evolution": ["Red Dwarf", "White Dwarf"]},
            "Yellow Dwarf": {"color": "#f1f1ad", "size": 60, "mass": 1.0, "temperature": 5800, 
                            "luminosity": 1.0, "lifespan": "10B years", "spectral": "G",
                            "evolution": ["Yellow Dwarf", "Red Giant", "Planetary Nebula", "White Dwarf"]},
            "Blue Giant": {"color": "#77a3b5", "size": 100, "mass": 10.0, "temperature": 30000, 
                        "luminosity": 10000, "lifespan": "10M years", "spectral": "O",
                        "evolution": ["Blue Giant", "Red Supergiant", "Supernova", "Neutron Star"]},
            "White Dwarf": {"color": "#f0f8ff", "size": 20, "mass": 0.6, "temperature": 10000, 
                        "luminosity": 0.001, "lifespan": "Trillions of years", "spectral": "D",
                        "evolution": ["White Dwarf", "Black Dwarf"]},
            "Neutron Star": {"color": "#8CCC8C", "size": 5, "mass": 1.4, "temperature": 600000, 
                            "luminosity": 0.0001, "lifespan": ">10^34 years", "spectral": "N",
                            "evolution": ["Neutron Star", "Black Hole"]}
        }
        
        self.current_type = "Yellow Dwarf"
        self.current_size = self.star_types[self.current_type]["size"]

        #-------Main content area with canvas and controls------------------
        main_container = tk.Frame(tab, bg="#201e25")
        main_container.pack(fill=tk.BOTH, expand=True, padx=10, pady=10)

        # Left side, canvas for star display
        left_frame = tk.Frame(main_container, bg="#201e25")
        left_frame.pack(side=tk.LEFT, fill=tk.BOTH, expand=True)

        # our mini universe
        canvas_frame = tk.LabelFrame(left_frame, text="Star Display", font=("Bitmgothic", 12, "bold"), 
                                bg="#201e25", fg="#b5a7d9")
        canvas_frame.pack(fill=tk.BOTH, expand=True, padx=5, pady=5)

        self.canvas = tk.Canvas(canvas_frame, width=400, height=400, bg="#0C0B0F", 
                            highlightthickness=1, highlightbackground="#3b3047")
        self.canvas.pack(fill=tk.BOTH, expand=True, padx=1, pady=1)
#--------------------------------------------------------------------------------------
# ---------------------------------Create star-----------------------------------
        self.star = self.canvas.create_oval(
            200 - self.current_size, 200 - self.current_size,
            200 + self.current_size, 200 + self.current_size,
            fill=self.star_types[self.current_type]["color"], outline=""
        )

        # Make star draggable 
        self.canvas.tag_bind(self.star, "<ButtonPress-1>", self.start_drag)
        self.canvas.tag_bind(self.star, "<B1-Motion>", self.do_drag)
        self.drag_data = {"x": 0, "y": 0}

#----------------Right side, Control panel with scrollable area----------------------------------------
        right_frame = tk.Frame(main_container, bg="#201e25", width=400)
        right_frame.pack(side=tk.RIGHT, fill=tk.Y, padx=1, pady=1)
        right_frame.pack_propagate(False)  # Prevent shrinking

        # Create a canvas for scrolling
        scroll_canvas = tk.Canvas(right_frame, bg="#201e25", highlightthickness=0)
        scroll_canvas.pack(side=tk.LEFT, fill=tk.BOTH, expand=True)

        # Add scrollbar
        scrollbar = tk.Scrollbar(right_frame, orient=tk.VERTICAL, command=scroll_canvas.yview)
        scrollbar.pack(side=tk.RIGHT, fill=tk.Y)
        scroll_canvas.configure(yscrollcommand=scrollbar.set)

        # Scrollable frame inside canvas
        scrollable_frame = tk.Frame(scroll_canvas, bg="#201e25")
        scroll_canvas.create_window((0, 0), window=scrollable_frame, anchor="nw")

        # Update scroll region when frame size changes
        def configure_scroll_region(event):
            scroll_canvas.configure(scrollregion=scroll_canvas.bbox("all"))
        scrollable_frame.bind("<Configure>", configure_scroll_region)

        # ================================ STAR BASIC CONTROLS ============================================
        basic_frame = tk.LabelFrame(scrollable_frame, text="Star Controls", font=("Bitmgothic", 10, "bold"),
                                bg="#3b3047", fg="#b5a7d9")
        basic_frame.pack(fill=tk.X, padx=5, pady=5)

        # Star type selector
        tk.Label(basic_frame, text="Star Type:", bg="#3b3047", fg="white", font=("Timetwist", 9)).pack(anchor=tk.W, padx=5, pady=2)
        self.type_combo = ttk.Combobox(basic_frame, values=list(self.star_types.keys()), 
                                    state="readonly", font=("Timetwist", 9))
        self.type_combo.set(self.current_type)
        self.type_combo.pack(fill=tk.X, padx=5, pady=2)
        self.type_combo.bind("<<ComboboxSelected>>", self.change_type)

 # =========================================== STAR PROPERTIES ============================================
        props_frame = tk.LabelFrame(scrollable_frame, text="Star Properties", font=("Bitmgothic", 10, "bold"),
                                bg="#3b3047", fg="#b5a7d9")
        props_frame.pack(fill=tk.X, padx=5, pady=5)

        props_display_frame = tk.Frame(props_frame, bg="#3b3047")
        props_display_frame.pack(fill=tk.X, padx=5, pady=5)
        
        self.temp_label = tk.Label(props_display_frame, text="5800 K", 
                                bg="#3b3047", fg="white", font=("Arial", 8))
        self.temp_label.pack(side=tk.LEFT, padx=5)
        
        self.lum_label = tk.Label(props_display_frame, text="1.0 L☉", 
                                bg="#3b3047", fg="white", font=("Arial", 8))
        self.lum_label.pack(side=tk.LEFT, padx=5)
        
        self.lifespan_label = tk.Label(props_display_frame, text="10B years", 
                                    bg="#3b3047", fg="white", font=("Arial", 8))
        self.lifespan_label.pack(side=tk.LEFT, padx=5)
        
        self.spectral_label = tk.Label(props_display_frame, text="G", 
                                    bg="#3b3047", fg="white", font=("Arial", 8))
        self.spectral_label.pack(side=tk.LEFT, padx=5)

#------------------------------sliders-------------------------------------
        # Mass slider for different star masses
        tk.Label(props_frame, text=f"Mass: {self.star_types[self.current_type]['mass']} M☉", 
                bg="#3b3047", fg="white", font=("Timetwist", 8)).pack(anchor=tk.W, padx=5, pady=2)
        self.mass_slider = tk.Scale(props_frame, from_=0.1, to=50, resolution=0.1, orient=tk.HORIZONTAL,
                                length=180, showvalue=True, bg="#3b3047", fg="white", 
                                highlightbackground="#3b3047", command=self.update_mass_display)
        self.mass_slider.set(1.0)
        self.mass_slider.pack(fill=tk.X, padx=5, pady=2)

        # Temperature slider
        tk.Label(props_frame, text=f"Temperature: {self.star_types[self.current_type]['temperature']} K", 
                bg="#3b3047", fg="white", font=("Timetwist", 8)).pack(anchor=tk.W, padx=5, pady=2)
        self.temp_slider = tk.Scale(props_frame, from_=2000, to=40000, orient=tk.HORIZONTAL,
                                length=180, showvalue=True, bg="#3b3047", fg="white",
                                highlightbackground="#3b3047", command=self.update_temp_display)
        self.temp_slider.set(self.star_types[self.current_type]["temperature"])
        self.temp_slider.pack(fill=tk.X, padx=5, pady=2)

        # Size slider for adjusting star size
        tk.Label(props_frame, text=f"Size: {self.current_size} pixels", 
                bg="#3b3047", fg="white", font=("Timetwist", 8)).pack(anchor=tk.W, padx=5, pady=2)
        self.size_slider = tk.Scale(props_frame, from_=10, to=200, orient=tk.HORIZONTAL,
                                length=180, showvalue=True, bg="#3b3047", fg="white",
                                highlightbackground="#3b3047", command=self.change_size)
        self.size_slider.set(self.current_size)
        self.size_slider.pack(fill=tk.X, padx=5, pady=2)

        # ===== EVOLUTION CONTROLS =====---------------------------------------------------------------------
        evolution_frame = tk.LabelFrame(scrollable_frame, text="Stellar Evolution", font=("Bitmgothic", 10, "bold"),
                                    bg="#3b3047", fg="#b5a7d9")
        evolution_frame.pack(fill=tk.X, padx=5, pady=5)

#-----------------------------------Evolution timeline-------------------------------
        tk.Label(evolution_frame, text="Evolution Timeline:", 
                bg="#3b3047", fg="white", font=("Timetwist", 8)).pack(anchor=tk.W, padx=5, pady=2)
        self.timeline_slider = tk.Scale(evolution_frame, from_=0, to=100, orient=tk.HORIZONTAL,
                                    length=180, showvalue=True, bg="#3b3047", fg="white",
                                    highlightbackground="#3b3047", command=self.show_evolution_stage)
        self.timeline_slider.set(0)
        self.timeline_slider.pack(fill=tk.X, padx=5, pady=2)
        
        # Evolution stage display
        self.evolution_label = tk.Label(evolution_frame, text="Main Sequence", bg="#3b3047", 
                                    fg="#d2d9a7", font=("Timetwist", 9, "bold"))
        self.evolution_label.pack(pady=5)

        #-----------------------STELLAR EVOLUTION----------------------------------------------
        tk.Button(evolution_frame, text="SEE EVOLUTION", bg="#ff6b6b", fg="white",
                font=("Bitmgothic", 10, "bold"), command=self.evolve_star,
                relief=tk.RAISED, bd=3).pack(fill=tk.X, padx=5, pady=10)

        # Mass warning for supernova
        self.mass_warning_label = tk.Label(evolution_frame, text="", bg="#3b3047", 
                                        fg="#ff6b6b", font=("Timetwist", 8, "bold"), wraplength=250)
        self.mass_warning_label.pack(pady=2)

        # ===== ADDITIONAL FEATURES =====----------------------------------------------------------------------
        features_frame = tk.LabelFrame(scrollable_frame, text="Additional Features", font=("Bitmgothic", 10, "bold"),
                                    bg="#3b3047", fg="#b5a7d9")
        features_frame.pack(fill=tk.X, padx=5, pady=5)

        # Add companion star feature
        tk.Button(features_frame, text="Add Companion Star", bg="#5b5079", fg="white",
                font=("Bitmgothic", 9), command=self.add_companion_star).pack(fill=tk.X, padx=5, pady=2)

    
        # --------------------------------===== EVENT DISPLAY =====-------------------------------------
        event_frame = tk.LabelFrame(scrollable_frame, text="Events", font=("Bitmgothic", 10, "bold"),
                                bg="#3b3047", fg="#b5a7d9")
        event_frame.pack(fill=tk.X, padx=5, pady=5)

        self.event_label = tk.Label(event_frame, text="No events yet...", bg="#3b3047", fg="#d2d9a7", 
                                font=("Timetwist", 8), wraplength=250, justify=tk.LEFT, height=4)
        self.event_label.pack(fill=tk.X, padx=5, pady=5)

        tk.Label(scrollable_frame, text="[Drag the star to move it around]", 
                bg="#201e25", fg="#b5a7d9", font=("Timetwist", 8)).pack(pady=10)

        # Start the pulsation animation
        self.animate_pulse()
        self.update_mass_display()  # Initial mass warning check
        
        return tab

    def update_mass_display(self, value=None):
        """Update mass display and show supernova warning"""
        if value is None:
            value = self.mass_slider.get()
        
        mass = float(value)
        star_type = self.type_combo.get()
        
        # Update mass label
        for widget in self.mass_slider.master.winfo_children():
            if isinstance(widget, tk.Label) and "Mass:" in widget.cget("text"):
                widget.config(text=f"Mass: {mass} M☉")
                break
        
        # Supernova warning for high mass stars
        if mass >= 8.0:
            self.mass_warning_label.config(text=f"⚠️ Mass ≥ 8 M☉: Will go SUPERNOVA!", fg="#ff6b6b")
        else:
            self.mass_warning_label.config(text=f"Mass < 8 M☉: Will become White Dwarf", fg="#d2d9a7")

    def update_temp_display(self, value=None):
        """Update temperature display"""
        if value is None:
            value = self.temp_slider.get()
        
        for widget in self.temp_slider.master.winfo_children():
            if isinstance(widget, tk.Label) and "Temperature:" in widget.cget("text"):
                widget.config(text=f"Temperature: {int(value)} K")
                break

    def evolve_star(self):
        """Animate the star's evolution with supernova check based on mass"""
        if not hasattr(self, 'star') or not self.canvas.find_withtag(self.star):
            return
        
        current_mass = float(self.mass_slider.get())
        
        # Clear previous events
        self.event_label.config(text="")
        
        # Determine fate based on mass
        if current_mass >= 8.0:
            self.trigger_supernova_evolution()
        else:
            self.trigger_normal_evolution()

    def trigger_supernova_evolution(self):
        """Animate supernova for high-mass stars"""
        self.event_label.config(text="Beginning stellar evolution...\nMass ≥ 8 M☉ - Supernova imminent!", fg="#ff6b6b")
        
        # Animation sequence
        self.root.after(1000, lambda: self.event_label.config(
            text="Star expanding to Red Supergiant...", fg="#ff4500"))
        
        self.root.after(3000, lambda: self.animate_supernova_explosion())

    def animate_supernova_explosion(self):
        """Animate the supernova explosion"""
        if not hasattr(self, 'star') or not self.canvas.find_withtag(self.star):
            return
        
        # Get star position
        coords = self.canvas.coords(self.star)
        center_x = (coords[0] + coords[2]) / 2
        center_y = (coords[1] + coords[3]) / 2
        
        # Phase 1: Brightening
        self.event_label.config(text="CORE COLLAPSE INITIATED!\nIron core can no longer support fusion!", fg="#ff0000")
        self.canvas.itemconfig(self.star, fill="#ffff00")  # Bright yellow
        
        self.root.after(1000, lambda: self.supernova_phase2(center_x, center_y))

    def supernova_phase2(self, center_x, center_y):
        """Second phase of supernova - explosion"""
        # Make star even brighter
        self.canvas.itemconfig(self.star, fill="#ffffff")
        
        # Create explosion rings
        for i in range(1, 4):
            ring = self.canvas.create_oval(
                center_x - (self.current_size * i), center_y - (self.current_size * i),
                center_x + (self.current_size * i), center_y + (self.current_size * i),
                outline="#ff6b00", width=3
            )
            self.root.after(i * 200, lambda r=ring: self.canvas.delete(r))
        
        self.event_label.config(text="SUPERNOVA! Star explodes with incredible energy!\nBrightness exceeds entire galaxy!", fg="#ff6b00")
        
        self.root.after(2000, lambda: self.supernova_phase3(center_x, center_y))

    def supernova_phase3(self, center_x, center_y):
        """Final phase - remnant formation"""
        # Remove the star
        self.canvas.delete(self.star)
        
        # Create supernova remnant
        if hasattr(self, 'supernova_photo') and self.supernova_photo:
            self.supernova_item = self.canvas.create_image(center_x, center_y, image=self.supernova_photo)
        
        # Determine remnant based on mass
        current_mass = float(self.mass_slider.get())
        if current_mass >= 20.0:
            remnant_text = "Neutron Star collapses further to Black Hole!"
            remnant_color = "#ff00ff"
            self.create_black_hole_remnant(center_x, center_y)
        else:
            remnant_text = "Neutron Star formed with powerful magnetic field!"
            remnant_color = "#00ff00"
            self.create_neutron_star_remnant(center_x, center_y)
        
        self.event_label.config(text=f"Supernova complete!\n{remnant_text}", fg=remnant_color)

    def trigger_normal_evolution(self):
        """Animate evolution for low-mass stars"""
        self.event_label.config(text="Beginning stellar evolution...\nMass < 8 M☉ - Peaceful evolution", fg="#d2d9a7")
        
        # Animation sequence for low-mass stars
        self.root.after(1000, lambda: self.event_label.config(
            text="Star expanding to Red Giant...", fg="#ff4500"))
        
        self.root.after(3000, lambda: self.animate_planetary_nebula())

    def reset_star(self):
        """Reset the star to its initial state"""
        if hasattr(self, 'supernova_item'):
            self.canvas.delete(self.supernova_item)
            del self.supernova_item
        
        # Recreate the star
        self.create_new_star()
        self.event_label.config(text="Star reset to initial state", fg="#b5a7d9")
        self.timeline_slider.set(0)

        # ---------------- Star control methods ----------------
    def change_type(self, event=None):
            """Change the star type and update all properties"""
            t = self.type_combo.get()
            self.current_type = t
            color = self.star_types[t]["color"]
            size = self.star_types[t]["size"]
        
            # Remove previous supernova if present
            if hasattr(self, "supernova_item"):
                self.canvas.delete(self.supernova_item)
                del self.supernova_item
                if hasattr(self, "event_label"):
                    self.event_label.config(text="")  # Clear explosion message

            # If no star exists (because it exploded), create a new one
            if not hasattr(self, 'star') or not self.canvas.find_withtag(self.star):
                self.create_new_star()
            
            # Update star appearance
            self.canvas.itemconfig(self.star, fill=color)
            self.change_size(size)
            
            # Update sliders and labels
            self.size_slider.set(size)
            self.mass_slider.set(self.star_types[t]["mass"])
            self.temp_slider.set(self.star_types[t]["temperature"])
            
            self.update_property_labels()
            self.timeline_slider.set(0)  # Reset evolution timeline

    def create_new_star(self):
            """Create a new star on the canvas"""
            self.current_size = self.star_types[self.current_type]["size"]
            self.star = self.canvas.create_oval(
                250 - self.current_size, 250 - self.current_size,
                250 + self.current_size, 250 + self.current_size,
                fill=self.star_types[self.current_type]["color"], outline=""
            )
            # Make it draggable
            self.canvas.tag_bind(self.star, "<ButtonPress-1>", self.start_drag)
            self.canvas.tag_bind(self.star, "<B1-Motion>", self.do_drag)

    def change_size(self, size):
            """Change the size of the star"""
            if isinstance(size, str):
                size = int(size)
            self.current_size = size
            
            if hasattr(self, 'star') and self.canvas.find_withtag(self.star):
                # Get current position
                coords = self.canvas.coords(self.star)
                if coords:
                    center_x = (coords[0] + coords[2]) / 2
                    center_y = (coords[1] + coords[3]) / 2
                    
                    # Resize around the center
                    self.canvas.coords(self.star,
                                    center_x - size, center_y - size,
                                    center_x + size, center_y + size)

    def start_drag(self, event):
            """Remember the starting position for drag"""
            self.drag_data["x"] = event.x
            self.drag_data["y"] = event.y

    def do_drag(self, event):
            """Handle dragging of the star"""
            if hasattr(self, 'star') and self.canvas.find_withtag(self.star):
                dx = event.x - self.drag_data["x"]
                dy = event.y - self.drag_data["y"]
                
                self.canvas.move(self.star, dx, dy)
                self.drag_data["x"] = event.x
                self.drag_data["y"] = event.y

    def update_property_labels(self):
            """Update the property display labels"""
            star_data = self.star_types[self.current_type]
            self.temp_label.config(text=f"{star_data['temperature']} K")
            self.lum_label.config(text=f"{star_data['luminosity']} L☉")
            self.lifespan_label.config(text=star_data['lifespan'])
            self.spectral_label.config(text=star_data['spectral'])

    def show_evolution_stage(self, value):
            """Show different stages of stellar evolution"""
            if not hasattr(self, 'evolution_label'):
                return
                
            value = int(value)
            evolution = self.star_types[self.current_type]["evolution"]
            stages = len(evolution)
            
            # Determine current stage based on slider value
            stage_index = min(int(value / (100 / stages)), stages - 1)
            current_stage = evolution[stage_index]
            
            self.evolution_label.config(text=current_stage)
            
            # Visual changes based on evolution stage
            if "Supernova" in current_stage and hasattr(self, 'star') and self.canvas.find_withtag(self.star):
                self.canvas.itemconfig(self.star, fill="#ff6b00")  # Orange for supernova

    def evolve_star(self):
            """Animate the star's evolution"""
            if not hasattr(self, 'star') or not self.canvas.find_withtag(self.star):
                return
                
            evolution = self.star_types[self.current_type]["evolution"]
            final_stage = evolution[-1]
            
            # Special effects for different final stages
            if "Supernova" in final_stage:
                self.trigger_supernova()
            elif "White Dwarf" in final_stage:
                self.shrink_to_dwarf()
            elif "Black Hole" in final_stage:
                self.collapse_to_black_hole()

    def trigger_supernova(self):
            """Animate a supernova explosion"""
            if not hasattr(self, 'star') or not self.canvas.find_withtag(self.star):
                return
                
            # Get star position
            coords = self.canvas.coords(self.star)
            center_x = (coords[0] + coords[2]) / 2
            center_y = (coords[1] + coords[3]) / 2
            
            # Remove the star
            self.canvas.delete(self.star)
            
            # Create explosion effect
            if hasattr(self, 'supernova_photo') and self.supernova_photo:
                self.supernova_item = self.canvas.create_image(center_x, center_y, image=self.supernova_photo)
            
            # Show explosion message
            self.event_label.config(text="SUPERNOVA! The star has exploded!", fg="#ff4500")
            
            # Schedule star rebirth as neutron star or black hole
            self.root.after(3000, self.rebirth_star)

    def rebirth_star(self):
            """Rebirth the star after supernova"""
            final_stage = self.star_types[self.current_type]["evolution"][-1]
            
            if "Neutron Star" in final_stage:
                self.current_type = "Neutron Star"
                self.type_combo.set("Neutron Star")
                self.change_type()
                self.event_label.config(text="The star has collapsed into a Neutron Star!", fg="#00ff00")
            elif "Black Hole" in final_stage:
                # Create a black hole representation
                self.create_black_hole()

    def create_black_hole(self):
            """Create a black hole representation"""
            coords = self.canvas.coords(self.star) if hasattr(self, 'star') and self.canvas.find_withtag(self.star) else [200, 200, 300, 300]
            center_x = (coords[0] + coords[2]) / 2
            center_y = (coords[1] + coords[3]) / 2
            
            # Create black hole with accretion disk
            self.star = self.canvas.create_oval(center_x-10, center_y-10, center_x+10, center_y+10, fill="black", outline="")
            # Simple accretion disk
            self.canvas.create_oval(center_x-30, center_y-30, center_x+30, center_y+30, outline="#87ceeb", width=2)
            
            self.event_label.config(text="The star has collapsed into a Black Hole!", fg="#ff00ff")

    def shrink_to_dwarf(self):
            """Animate shrinking to white dwarf"""
            if hasattr(self, 'star') and self.canvas.find_withtag(self.star):
                sizes = [self.current_size, 15, 10, 5]
                self.animate_shrink(sizes, 0)

    def animate_shrink(self, sizes, index):
            """Animate the shrinking process"""
            if index < len(sizes) and hasattr(self, 'star') and self.canvas.find_withtag(self.star):
                self.change_size(sizes[index])
                self.root.after(500, self.animate_shrink, sizes, index + 1)
            else:
                self.event_label.config(text="The star has become a White Dwarf!", fg="#f0f8ff")

    def collapse_to_black_hole(self):
            """Animate collapse to black hole"""
            if hasattr(self, 'star') and self.canvas.find_withtag(self.star):
                # Quick shrink then create black hole
                sizes = [self.current_size, 20, 5, 2]
                self.animate_collapse(sizes, 0)

    def animate_collapse(self, sizes, index):
            """Animate the collapse process"""
            if index < len(sizes) and hasattr(self, 'star') and self.canvas.find_withtag(self.star):
                self.change_size(sizes[index])
                # Change color to darker shades
                colors = [self.star_types[self.current_type]["color"], "#800000", "#400000", "#000000"]
                self.canvas.itemconfig(self.star, fill=colors[min(index, len(colors)-1)])
                self.root.after(400, self.animate_collapse, sizes, index + 1)
            else:
                self.create_black_hole()

    def add_companion_star(self):
            """Add a companion star to create a binary system"""
            if not hasattr(self, 'star') or not self.canvas.find_withtag(self.star):
                return
                
            # Get main star position
            coords = self.canvas.coords(self.star)
            center_x = (coords[0] + coords[2]) / 2
            center_y = (coords[1] + coords[3]) / 2
            
            # Create companion star (smaller, different color)
            companion_size = self.current_size // 2
            offset = self.current_size * 2  # Distance from main star
            
            self.companion_star = self.canvas.create_oval(
                center_x + offset - companion_size, center_y - companion_size,
                center_x + offset + companion_size, center_y + companion_size,
                fill="#ff6b6b", outline=""
            )
            
            # Make companion draggable too
            self.canvas.tag_bind(self.companion_star, "<ButtonPress-1>", self.start_drag)
            self.canvas.tag_bind(self.companion_star, "<B1-Motion>", self.do_drag)
            
            self.event_label.config(text="Binary star system created!", fg="#ff6b6b")

    def animate_pulse(self):
            """Create a gentle pulsating effect for the star"""
            if hasattr(self, 'star') and self.canvas.find_withtag(self.star):
                # Slightly vary the size for pulsation effect
                base_size = self.size_slider.get()
                pulse_size = base_size + (2 if int(self.root.tk.call('winfo', 'exists', self.root._w)) % 2 == 0 else -2)
                
                current_coords = self.canvas.coords(self.star)
                if current_coords:
                    center_x = (current_coords[0] + current_coords[2]) / 2
                    center_y = (current_coords[1] + current_coords[3]) / 2
                    
                    self.canvas.coords(self.star,
                                    center_x - pulse_size, center_y - pulse_size,
                                    center_x + pulse_size, center_y + pulse_size)
            
            # Continue pulsation
            self.root.after(1000, self.animate_pulse)

    def save_current_star(self):
            """Save the current star to the data file"""
            star_data = {
                "name": self.name_entry.get() or "Unnamed Star",
                "type": self.current_type,
                "mass": self.mass_slider.get(),
                "temperature": self.temp_slider.get(),
                "size": self.current_size,
                "timestamp": datetime.now().isoformat()
            }
            
            self.stars.append(star_data)
            self.save_stars_data()
            self.update_star_listbox()
            
            print(f"★ Saved: {star_data['name']} ({star_data['type']})")

    def load_star(self, event):
            """Load a selected star from the list"""
            selection = self.star_listbox.curselection()
            if selection:
                index = selection[0]
                if index < len(self.stars):
                    star_data = self.stars[index]
                    
                    # Update UI with loaded star data
                    self.name_entry.delete(0, tk.END)
                    self.name_entry.insert(0, star_data["name"])
                    
                    self.type_combo.set(star_data["type"])
                    self.change_type()
                    
                    self.mass_slider.set(star_data["mass"])
                    self.temp_slider.set(star_data["temperature"])
                    self.size_slider.set(star_data["size"])
                    
                    print(f"☆ Loaded: {star_data['name']}")

    def load_stars_data(self):
            """Load stars from JSON file"""
            try:
                if os.path.exists(self.data_file):
                    with open(self.data_file, 'r') as f:
                        self.stars = json.load(f)
                    print(f"Loaded {len(self.stars)} saved stars")
            except Exception as e:
                print(f"Error loading stars data: {e}")
                self.stars = []

    def save_stars_data(self):
            """Save stars to JSON file"""
            try:
                with open(self.data_file, 'w') as f:
                    json.dump(self.stars, f, indent=2)
                print("Stars data saved successfully")
            except Exception as e:
                print(f"Error saving stars data: {e}")

    def update_star_listbox(self):
            """Update the listbox with current stars"""
            if hasattr(self, 'star_listbox'):
                self.star_listbox.delete(0, tk.END)
                for star in self.stars:
                    display_text = f"{star['name']} ({star['type']}) - {star['mass']} M☉"
                    self.star_listbox.insert(tk.END, display_text)

def main():
    """Main function to run the application"""
    root = tk.Tk()
    app = StarApp(root)
    
    # Load initial stars and update list
    app.update_star_listbox()
    app.update_property_labels()
    
    root.mainloop()

if __name__ == "__main__":
    main()
