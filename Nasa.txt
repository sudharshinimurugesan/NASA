x = int (input("Enter the value of X:"))
y = int (input("Enter the value of Y:"))
direction = input("Enter the direction of rover:")
xaxis = int (input("Enter the value of X-axis:"))
yaxis = int (input("Enter the value of Y-axis:"))
negxaxis = int (input("Enter the value of Negative X-axis:"))
negyaxis = int (input("Enter the value of Negative Y-axis:"))
def turnLeft():
  print("Turning Left")
  global direction

  if (direction == "N"):
    direction = "W"
  elif (direction == "W"):
    direction = "S"
  elif (direction == "S"):
    direction = "E"
  elif (direction == "E"):
    direction = "N"
def turnRight():
  print("Turning Right")
  global direction

  if (direction == "N"):
    direction = "E"
  elif (direction == "E"):
    direction = "S"
  elif (direction == "S"):
    direction = "W"
  elif (direction == "W"):
    direction = "N"
def moveForward():
  print("Moving Forward")
  global x , y , direction

  if (direction == "N"):
    y = y + 1
  elif (direction == "E"):
    x = x + 1
  elif (direction == "S"):
    y = y - 1
  elif (direction == "W"):
    x = x - 1

  print("X : ",x)
  print("Y : ",y)

commands = ["M","M","R","M","M","R"]
for c in commands:
 print(c)
 if c == "L":
  turnLeft()
 elif c == "R":
  turnRight()
 elif c == "M":
  moveForward()
print(x)
print(y)
print(direction)

# Project 4 - Code for two Rover in Mars
x1 = 3
y1 = 3
direction1 ="E"
commands1 = ["M","M","R","M","M","R","M","R","R","M"]
x2 = 1
y2 = 2
direction2 = "N"
commands2 = ["M","M","R","M","M","R"]
def turnLeft(direction):
  if (direction == "N"):
    direction = "W"
  elif (direction == "W"):
    direction = "S"
  elif (direction == "S"):
    direction = "E"
  elif (direction == "E"):
    direction = "N"
def turnRight(direction):

  if (direction == "N"):
    direction = "E"
  elif (direction == "E"):
    direction = "S"
  elif (direction == "S"):
    direction = "W"
  elif (direction == "W"):
    direction = "N"
def moveForward(x,y,direction):

  if (direction == "N"):
    y = y + 1
  elif (direction == "E"):
    x = x + 1
  elif (direction == "S"):
    y = y - 1
  elif (direction == "W"):
    x = x - 1
  return x,y
def run_rover(x,y,direction,commands,name):
 print(f"Running {name} :") 
 for c in commands:
  print(c)
  if c == "L":
   dirction = turnLeft(direction)
  elif c == "R":
   direction = turnRight(direction)
  elif c == "M":
   x,y = moveForward(x,y,direction)
  print(f"Command {c} -> X:{x} Y:{y} dir:{direction}")
 print(f"Final {name} : X:{x}, Y:{y} dir:{direction}")
 print("-" * 40)
 return x, y, direction
# run both rovers
x1,y1,direction1 = run_rover(x1,y1,direction1,commands1,"Rover 1")
x2,y2,direction = run_rover(x2,y2,direction2,commands2,"Rover 2")


# Rover 1 starting position and direction
x1, y1, dir1 = 1, 2, "N"
commands1 = ["L", "M", "L", "M", "L", "M", "L", "M", "M"]

# Rover 2 starting position and direction
x2, y2, dir2 = 3, 3, "E"
commands2 = ["M", "M", "R", "M", "M", "R", "M", "R", "R", "M"]

def turn_left(direction):
    if direction == "N": return "W"
    if direction == "W": return "S"
    if direction == "S": return "E"
    if direction == "E": return "N"

def turn_right(direction):
    if direction == "N": return "E"
    if direction == "E": return "S"
    if direction == "S": return "W"
    if direction == "W": return "N"

def move_forward(x, y, direction):
    if direction == "N": y += 1
    elif direction == "E": x += 1
    elif direction == "S": y -= 1
    elif direction == "W": x -= 1
    return x, y

def run_rover(x, y, direction, commands, name):
    print(f"Running {name}:")
    for c in commands:
        if c == "L":
            direction = turn_left(direction)
        elif c == "R":
            direction = turn_right(direction)
        elif c == "M":
            x, y = move_forward(x, y, direction)
        print(f"Command {c} -> x:{x} y:{y} dir:{direction}")
    print(f"Final {name}: x:{x}, y:{y}, dir:{direction}")
    print("-" * 40)
    return x, y, direction

# Run both rovers
x1, y1, dir1 = run_rover(x1, y1, dir1, commands1, "Rover1")
x2, y2, dir2 = run_rover(x2, y2, dir2, commands2, "Rover2")