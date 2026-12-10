# Golf Hole Stroke Card — Python Tkinter

A minimal single-file Python Tkinter application for tracking golf hole strokes across 9 holes with live scoring relative to par.

## Features
- 9-hole table with pre-set Par values
- Spinbox inputs per hole (1–20 strokes)
- Live per-hole vs-par indicator (E / +N / -N)
- Live total strokes and overall score vs par

## Requirements
- Python 3.x (Tkinter is included in the standard library)

## Run

```bash
python golf_stroke_card.py
```

## Source Code

```python
import tkinter as tk

PARS = [4, 3, 5, 4, 4, 3, 5, 4, 4]

def update_totals(*args):
    total_strokes = 0
    total_par = sum(PARS)
    valid = True
    for i, var in enumerate(stroke_vars):
        try:
            s = int(var.get())
            total_strokes += s
            diff = s - PARS[i]
            if diff > 0:
                diff_labels[i].config(text=f"+{diff}", fg="red")
            elif diff < 0:
                diff_labels[i].config(text=str(diff), fg="blue")
            else:
                diff_labels[i].config(text="E", fg="green")
        except ValueError:
            diff_labels[i].config(text="-", fg="gray")
            valid = False

    if valid:
        rel = total_strokes - total_par
        rel_str = f"+{rel}" if rel > 0 else str(rel) if rel < 0 else "E"
        lbl_total_strokes.config(text=str(total_strokes))
        lbl_rel.config(text=rel_str, fg="red" if rel > 0 else "blue" if rel < 0 else "green")
    else:
        lbl_total_strokes.config(text="-")
        lbl_rel.config(text="-", fg="gray")

root = tk.Tk()
root.title("Golf Hole Stroke Card")
root.resizable(False, False)

headers = ["Hole", "Par", "Strokes", "vs Par"]
col_widths = [6, 6, 10, 8]

header_frame = tk.Frame(root, bg="#2d6a2d")
header_frame.pack(fill="x")

for j, h in enumerate(headers):
    tk.Label(
        header_frame, text=h, font=("Arial", 11, "bold"),
        bg="#2d6a2d", fg="white", width=col_widths[j], pady=6
    ).grid(row=0, column=j, padx=2)

stroke_vars = []
diff_labels = []

for i, par in enumerate(PARS):
    bg = "#f0f7f0" if i % 2 == 0 else "#dceadc"
    row_frame = tk.Frame(root, bg=bg)
    row_frame.pack(fill="x")

    tk.Label(row_frame, text=str(i + 1), font=("Arial", 10),
             bg=bg, width=col_widths[0]).grid(row=0, column=0, padx=2, pady=3)
    tk.Label(row_frame, text=str(par), font=("Arial", 10),
             bg=bg, width=col_widths[1]).grid(row=0, column=1, padx=2)

    var = tk.StringVar(value=str(par))
    stroke_vars.append(var)
    var.trace_add("write", update_totals)

    sb = tk.Spinbox(row_frame, from_=1, to=20, textvariable=var,
                    width=col_widths[2] - 2, font=("Arial", 10), justify="center")
    sb.grid(row=0, column=2, padx=4)

    dl = tk.Label(row_frame, text="E", font=("Arial", 10, "bold"),
                  fg="green", bg=bg, width=col_widths[3])
    dl.grid(row=0, column=3, padx=2)
    diff_labels.append(dl)

sep = tk.Frame(root, height=2, bg="#2d6a2d")
sep.pack(fill="x", pady=(4, 0))

totals_frame = tk.Frame(root, bg="#e8f5e8", pady=8)
totals_frame.pack(fill="x")

tk.Label(totals_frame, text="Total Strokes:", font=("Arial", 11, "bold"),
         bg="#e8f5e8").pack(side="left", padx=(20, 4))
lbl_total_strokes = tk.Label(totals_frame, text=str(sum(PARS)),
                              font=("Arial", 11, "bold"), bg="#e8f5e8", fg="#1a1a1a")
lbl_total_strokes.pack(side="left")

tk.Label(totals_frame, text="   Score vs Par:", font=("Arial", 11, "bold"),
         bg="#e8f5e8").pack(side="left", padx=(20, 4))
lbl_rel = tk.Label(totals_frame, text="E", font=("Arial", 12, "bold"),
                   bg="#e8f5e8", fg="green")
lbl_rel.pack(side="left")

root.mainloop()
```

## Score Colour Guide

| Display | Meaning         | Colour |
|---------|-----------------|--------|
| `E`     | Even par        | Green  |
| `+N`    | Over par        | Red    |
| `-N`    | Under par       | Blue   |
