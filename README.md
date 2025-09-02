import tkinter as tk
from tkinter import messagebox

# Path to hosts file
hosts_path = r"C:\Windows\System32\drivers\etc\hosts"  # Windows
# hosts_path = "/etc/hosts"  # Linux/Mac
redirect = "127.0.0.1"

# Function to block website
def block_site():
    website = entry.get().strip()
    if website:
        with open(hosts_path, "r+") as file:
            content = file.read()
            if website not in content:
                file.write(redirect + " " + website + "\n")
        messagebox.showinfo("Blocked", f"{website} is Blocked 🚫")
    else:
        messagebox.showwarning("Input Error", "Please enter a website!")

# Function to unblock website
def unblock_site():
    website = entry.get().strip()
    if website:
        with open(hosts_path, "r+") as file:
            lines = file.readlines()
            file.seek(0)
            for line in lines:
                if website not in line:
                    file.write(line)
            file.truncate()
        messagebox.showinfo("Unblocked", f"{website} is Unblocked ✅")
    else:
        messagebox.showwarning("Input Error", "Please enter a website!")

# GUI setup
root = tk.Tk()
root.title("Website Blocker App")
root.geometry("400x250")
root.resizable(False, False)

label = tk.Label(root, text="Enter Website to Block/Unblock", font=("Arial", 12))
label.pack(pady=10)

entry = tk.Entry(root, width=40, font=("Arial", 12))
entry.pack(pady=5)

block_btn = tk.Button(root, text="🚫 Block", command=block_site, bg="red", fg="white", font=("Arial", 12))
block_btn.pack(pady=5)

unblock_btn = tk.Button(root, text="✅ Unblock", command=unblock_site, bg="green", fg="white", font=("Arial", 12))
unblock_btn.pack(pady=5)

root.mainloop()
import tkinter as tk
from tkinter import messagebox

# Path to hosts file
hosts_path = r"C:\Windows\System32\drivers\etc\hosts"  # Windows
# hosts_path = "/etc/hosts"  # Linux/Mac
redirect = "127.0.0.1"

def load_blocked_sites():
    blocked = []
    try:
        with open(hosts_path, "r") as file:
            lines = file.readlines()
            for line in lines:
                if redirect in line:
                    site = line.split()[1]
                    blocked.append(site)
    except:
        pass
    return blocked

def update_listbox():
    blocked_sites = load_blocked_sites()
    listbox.delete(0, tk.END)
    for site in blocked_sites:
        listbox.insert(tk.END, site)

def block_site():
    website = entry.get().strip()
    if website:
        with open(hosts_path, "r+") as file:
            content = file.read()
            if website not in content:
                file.write(redirect + " " + website + "\n")
        messagebox.showinfo("Blocked", f"{website} is Blocked 🚫")
        update_listbox()
    else:
        messagebox.showwarning("Input Error", "Please enter a website!")

def unblock_site():
    website = entry.get().strip()
    if website:
        with open(hosts_path, "r+") as file:
            lines = file.readlines()
            file.seek(0)
            for line in lines:
                if website not in line:
                    file.write(line)
            file.truncate()
        messagebox.showinfo("Unblocked", f"{website} is Unblocked ✅")
        update_listbox()
    else:
        messagebox.showwarning("Input Error", "Please enter a website!")

# GUI setup
root = tk.Tk()
root.title("Website Blocker App")
root.geometry("500x350")
root.resizable(False, False)

label = tk.Label(root, text="Enter Website to Block/Unblock", font=("Arial", 12))
label.pack(pady=10)

entry = tk.Entry(root, width=40, font=("Arial", 12))
entry.pack(pady=5)

block_btn = tk.Button(root, text="🚫 Block", command=block_site, bg="red", fg="white", font=("Arial", 12))
block_btn.pack(pady=5)

unblock_btn = tk.Button(root, text="✅ Unblock", command=unblock_site, bg="green", fg="white", font=("Arial", 12))
unblock_btn.pack(pady=5)

list_label = tk.Label(root, text="Currently Blocked Websites:", font=("Arial", 12, "bold"))
list_label.pack(pady=10)

listbox = tk.Listbox(root, width=50, height=8, font=("Arial", 12))
listbox.pack(pady=5)

update_listbox()

root.mainloop()
