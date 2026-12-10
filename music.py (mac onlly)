import io
import os
import tkinter as tk
from tkinter import messagebox
from mutagen.id3 import ID3, APIC
from mutagen.mp3 import MP3
from PIL import Image, ImageTk
import pygame

pygame.mixer.init()

cover_size = (140, 140)
fallback_cover_names = ("cover.jpg", "cover.jpeg", "folder.jpg", "folder.jpeg")

window = tk.Tk()
window.title("Music Player")
window.configure(bg="#e8eef7")
window.geometry("320x480")


def to_cover_photo(image):
    """Resize a PIL Image to cover_size without distortion and return PhotoImage."""
    resized = image.copy()
    resized.thumbnail(cover_size, Image.Resampling.LANCZOS)

    canvas = Image.new("RGB", cover_size, color="#dbe4f0")
    offset = (
        (cover_size[0] - resized.width) // 2,
        (cover_size[1] - resized.height) // 2,
    )
    canvas.paste(resized, offset)
    return ImageTk.PhotoImage(canvas)


def make_placeholder_photo():
    placeholder = Image.new("RGB", cover_size, color="#cbd5e0")
    return ImageTk.PhotoImage(placeholder)


placeholder_photo = make_placeholder_photo()


def extract_embedded_image(filepath):
    """Return a PIL Image from embedded MP3 art, or None."""
    try:
        audio = MP3(filepath, ID3=ID3)
        if not audio.tags:
            return None

        for tag in audio.tags.values():
            if isinstance(tag, APIC) and tag.data:
                return Image.open(io.BytesIO(tag.data))
    except Exception:
        return None

    return None


def find_local_jpg_image(song_title, mp3_filepath):
    """Check for '<song> cover.jpg', '<song>.jpg', then common folder cover names."""
    folder = os.path.dirname(os.path.abspath(mp3_filepath))
    candidate_names = [
        f"{song_title} cover.jpg",
        f"{song_title} cover.jpeg",
        f"{song_title} cover.JPG",
        f"{song_title} cover.JPEG",
        f"{song_title}.jpg",
        f"{song_title}.jpeg",
        f"{song_title}.JPG",
        f"{song_title}.JPEG",
        *fallback_cover_names,
    ]

    for name in candidate_names:
        candidate_path = os.path.join(folder, name)
        if os.path.isfile(candidate_path):
            try:
                return Image.open(candidate_path)
            except Exception:
                continue

    return None


def get_cover_photo(song_title, mp3_filepath):
    """Resolve cover art from embedded tags or local .jpg/.jpeg files."""
    if not mp3_filepath or not os.path.exists(mp3_filepath):
        return None

    pil_image = extract_embedded_image(mp3_filepath)
    if pil_image is None:
        pil_image = find_local_jpg_image(song_title, mp3_filepath)

    if pil_image is None:
        return None

    try:
        return to_cover_photo(pil_image)
    except Exception:
        return None


def get_selected_filepath():
    selected = song_list.curselection()
    if not selected:
        return None, None
    song_title = song_list.get(selected[0])
    return song_title, f"{song_title}.mp3"


def update_cover_art(event=None):
    song_title, filename = get_selected_filepath()
    photo = get_cover_photo(song_title, filename)

    if photo:
        cover_label.config(image=photo, text="")
        cover_label.image = photo
    else:
        cover_label.config(
            image=placeholder_photo,
            text="No Cover",
            compound=tk.CENTER,
            fg="#4a5568",
        )
        cover_label.image = placeholder_photo


def load_songs():
    mp3_files = sorted(
        [file for file in os.listdir(".") if file.lower().endswith(".mp3")],
        key=str.lower,
    )
    song_list.delete(0, tk.END)

    if not mp3_files:
        song_list.insert(tk.END, "No .mp3 files found")
        song_list.config(state="disabled")
        play.config(state="disabled")
        update_cover_art()
        return

    for song in mp3_files:
        song_list.insert(tk.END, os.path.splitext(song)[0])

    song_list.selection_set(0)
    update_cover_art()


def play_music():
    try:
        song_title, filename = get_selected_filepath()
        if not song_title:
            messagebox.showwarning("Selection Required", "Please click on a song in the list first!")
            return

        update_cover_art()

        if os.path.exists(filename):
            if pygame.mixer.music.get_busy():
                pygame.mixer.music.stop()

            pygame.mixer.music.load(filename)
            pygame.mixer.music.play()
            status_label.config(text=f"Now playing: {song_title}")
        else:
            messagebox.showerror("Error", f"Could not find '{filename}' in this folder.")

    except pygame.error as e:
        messagebox.showerror("Playback Error", f"Could not decode file.\nDetails: {e}")


def stop_music():
    pygame.mixer.music.stop()
    status_label.config(text="Music stopped.")


title = tk.Label(
    window,
    text="Music Player",
    font=("Arial", 18, "bold"),
    fg="#1a365d",
    bg="#e8eef7",
)
title.pack(pady=(12, 4))

status_label = tk.Label(
    window,
    text="Select a song to play",
    font=("Arial", 9),
    fg="#4a5568",
    bg="#e8eef7",
)
status_label.pack()

# Cover Art Display
cover_frame = tk.Frame(window, bg="#b8c7dc", padx=2, pady=2)
cover_frame.pack(pady=(10, 6))

cover_label = tk.Label(
    cover_frame,
    image=placeholder_photo,
    text="No Cover",
    compound=tk.CENTER,
    font=("Arial", 10, "bold"),
    fg="#4a5568",
    bg="#cbd5e0",
    width=cover_size[0],
    height=cover_size[1],
)
cover_label.image = placeholder_photo
cover_label.pack()

# Song List
song_list = tk.Listbox(window, width=30, height=6, font=("Arial", 10))
song_list.pack(pady=8, padx=20)
song_list.bind("<<ListboxSelect>>", update_cover_art)

# Control Buttons Frame
btn_frame = tk.Frame(window, bg="#e8eef7")
btn_frame.pack(pady=6)

play = tk.Button(
    btn_frame,
    text="Play",
    font=("Arial", 11, "bold"),
    bg="#2b6cb0",
    fg="white",
    activebackground="#1a4a80",
    activeforeground="white",
    cursor="hand2",
    padx=15,
    pady=4,
    command=play_music,
)
play.pack(side=tk.LEFT, padx=5)

stop = tk.Button(
    btn_frame,
    text="Stop",
    font=("Arial", 11, "bold"),
    bg="#c53030",
    fg="white",
    activebackground="#9b2c2c",
    activeforeground="white",
    cursor="hand2",
    padx=15,
    pady=4,
    command=stop_music,
)
stop.pack(side=tk.LEFT, padx=5)

load_songs()

window.mainloop()
