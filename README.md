# 🎨 Hirst Painting with Python Turtle 🐢  

Welcome to my **Day 18** project of the **Python Bootcamp** 🚀  
I’ve now entered the **intermediate step** of my journey, and this project is inspired by **Damien Hirst’s dot paintings** 🖼️.  

---

## 📌 Project Overview
This program uses the **Turtle graphics library** in Python to create a **10x10 grid of colorful dots**.  
Each dot is randomly colored 🎲 using RGB values (0–255), giving a unique and modern-art feel.  

---

## 🛠️ How It Works

### 🔑 Key Steps:
1. **Import Libraries**  
   ```python
   import turtle
   import random
   ```
- `turtle` 🐢 → for drawing.
- `random 🎲` → for generating random colors.
---

2. **Setup the Turtle**
```python
tim = turtle.Turtle()
turtle.colormode(255)
tim.speed("fastest")
tim.penup()
tim.hideturtle()
```
- Makes the turtle super fast ⚡
- Hides the turtle so we only see dots 👀
- Enables RGB colors (0–255) 🎨

---
3. **Random Color Generator**
```python
def random_color():
    r = random.randint(0,255)
    g = random.randint(0,255)
    b = random.randint(0,255)
    return (r, g, b)
```
- Picks a **random red, green, blue value** for each dot.
---
4. **Positioning the Turtle**
```python
tim.setheading(235)
tim.forward(350)
tim.setheading(0)
```
- Moves turtle to **bottom-left corner** to start painting from there.
---
5. **Drawing the Grid of Dots**
```python
number_of_dots = 100

for dot_count in range(1, number_of_dots + 1):
    tim.dot(20, random_color())  # 🎨 draw a dot
    tim.forward(50)              # ➡️ move to next spot

    if dot_count % 10 == 0:      # 📏 row complete
        tim.setheading(90)       # ⬆️ move up
        tim.forward(50)
        tim.setheading(180)      # ⬅️ move back
        tim.forward(500)
        tim.setheading(0)        # reset ➡️
```
- Draws **100 dots** in a 10x10 grid.
- Moves to the next line after every 10 dots.
---
6. **Exit on Click**
```python
screen = turtle.Screen()
screen.exitonclick()
```
- Keeps the painting open until user clicks 🖱️
---
## 🎯 Final Output
- A **10x10 grid** of randomly colored dots
- Inspired by Damien Hirst’s paintings 🎨
- Looks like a modern art canvas 🖼️
---
## 🚀 My Bootcamp Journey
- 📅 **Day 18** of the Python Bootcamp
- 🏆 Now in the **intermediate stage**
- 🐍 Learning how to combine creativity with Python
---