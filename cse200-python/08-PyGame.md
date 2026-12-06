# 08 — PyGame (Lab এ করানো হয়েছে)

PyGame হলো Python এ ছোট game ও animation বানানোর library। নিজেই code লিখে একটা window খুলে সেখানে আকৃতি আঁকা, নড়ানো, key press ধরা যায়।

Install: `pip install pygame` (terminal এ)।

> ⚠️ এই note এ সাধারণ PyGame pattern দেওয়া আছে। Lab এ তোমার teacher যেসব code করিয়েছেন সেগুলো আগে দেখো, কারণ exam সেখান থেকেই আসবে।

## মূল ধারণা: Game Loop

Game হলো একটা **অসীম loop**, যেটা প্রতি সেকেন্ডে অনেকবার এই ৩ কাজ করে:

1. **Event ধরা** — key/mouse/close button
2. **Update** — object এর position বদলানো
3. **Draw** — পর্দায় আঁকা

## সবচেয়ে ছোট PyGame program (Skeleton) ⭐

```python
import pygame

pygame.init()                                   # শুরু
screen = pygame.display.set_mode((600, 400))    # window (width, height)
pygame.display.set_caption("My First Game")
clock = pygame.time.Clock()

running = True
while running:
    for event in pygame.event.get():            # 1. events
        if event.type == pygame.QUIT:           # X চাপলে
            running = False

    screen.fill((255, 255, 255))                # 3. পর্দা সাদা করো (RGB)
    pygame.display.flip()                       # পর্দা update
    clock.tick(60)                              # 60 FPS

pygame.quit()
```

প্রতিটা line:
- `pygame.init()` — সব module চালু।
- `set_mode((w, h))` — window বানায়। Coordinate system: **বাম-উপরের কোণ (0,0)**, ডানে গেলে x বাড়ে, **নিচে গেলে y বাড়ে**।
- `QUIT` event না ধরলে window বন্ধ হবে না।
- `fill` দিয়ে প্রতি frame এ পর্দা মুছতে হয়, নইলে আগের আঁকা থেকে যায়।
- `flip()` / `update()` না দিলে কিছুই দেখা যাবে না।
- `clock.tick(60)` — সর্বোচ্চ 60 frame/sec (গতি স্থির রাখে)।

## Color (RGB: 0–255)

```python
WHITE = (255, 255, 255)
BLACK = (0, 0, 0)
RED   = (255, 0, 0)
GREEN = (0, 255, 0)
BLUE  = (0, 0, 255)
```

## আকৃতি আঁকা

```python
pygame.draw.rect(screen, RED, (x, y, width, height))     # আয়তক্ষেত্র
pygame.draw.circle(screen, BLUE, (300, 200), 30)         # কেন্দ্র, ব্যাসার্ধ
pygame.draw.line(screen, BLACK, (0, 0), (100, 100), 3)   # শুরু, শেষ, বেধ
```

## নড়ানো: একটা বর্গ চালানো (Key ধরে) ⭐

```python
import pygame
pygame.init()
screen = pygame.display.set_mode((600, 400))
clock = pygame.time.Clock()

x, y = 100, 100
speed = 5

running = True
while running:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    keys = pygame.key.get_pressed()       # যে key ধরে আছে
    if keys[pygame.K_LEFT]:
        x -= speed
    if keys[pygame.K_RIGHT]:
        x += speed
    if keys[pygame.K_UP]:
        y -= speed
    if keys[pygame.K_DOWN]:
        y += speed

    screen.fill((255, 255, 255))
    pygame.draw.rect(screen, (255, 0, 0), (x, y, 50, 50))
    pygame.display.flip()
    clock.tick(60)

pygame.quit()
```

`get_pressed()` ধরে-থাকা key এর জন্য; `event.type == pygame.KEYDOWN` একবার চাপার জন্য:

```python
if event.type == pygame.KEYDOWN:
    if event.key == pygame.K_SPACE:
        print("Space pressed")
```

## আপনাআপনি নড়া + দেয়ালে ধাক্কা (bouncing ball)

```python
x, y = 300, 200
dx, dy = 4, 3

# loop এর ভিতরে:
x += dx
y += dy
if x <= 20 or x >= 580:    # বাম/ডান দেয়াল (ব্যাসার্ধ 20, width 600)
    dx = -dx
if y <= 20 or y >= 380:    # উপর/নিচ
    dy = -dy
pygame.draw.circle(screen, (0, 0, 255), (x, y), 20)
```

## Rect আর Collision (ধাক্কা)

```python
player = pygame.Rect(100, 100, 50, 50)      # x, y, w, h
enemy  = pygame.Rect(120, 110, 40, 40)

if player.colliderect(enemy):
    print("Hit!")

player.x += 5          # rect এর .x .y .left .right .top .bottom .center
```

## Mouse

```python
mx, my = pygame.mouse.get_pos()
if event.type == pygame.MOUSEBUTTONDOWN:
    print("Clicked at", event.pos)
```

## Text / Score দেখানো

```python
font = pygame.font.SysFont(None, 36)
text = font.render("Score: " + str(score), True, (0, 0, 0))
screen.blit(text, (10, 10))      # blit = পর্দায় বসাও
```

## Image / Sound (সংক্ষেপে)

```python
img = pygame.image.load("player.png")
screen.blit(img, (x, y))
```

## Draw order

পরে আঁকা জিনিস উপরে থাকে। `fill` সবার আগে, `flip` সবার শেষে।

## সাধারণ ভুল

- `pygame.init()` না ডাকা।
- Loop এর ভিতরে `screen.fill` না দেওয়া → ছবি ঝাপসা/ট্রেইল।
- `flip()` ভুলে যাওয়া → কালো পর্দা।
- Event loop না রাখা → window "Not Responding"।
- `pygame.QUIT` handle না করা।
- y-axis উল্টো ভাবা: উপরে যেতে `y -= speed`।

## Exam Tips

- Game loop এর ৩ ধাপ বর্ণনা।
- Skeleton code লেখা (init → set_mode → loop → QUIT → quit)।
- `pygame.draw.rect/circle` এর parameter।
- Key ধরে object নড়ানো।
