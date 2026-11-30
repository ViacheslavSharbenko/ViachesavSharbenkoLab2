from PIL import Image

width = 960
height = 540
image = Image.new("RGB", (width, height), "white")

with open("DS8.txt", encoding="utf-8-sig") as dataset:
    for line in dataset:
        if line.strip():
            x, y = map(int, line.split())
            image.putpixel((x, height - 1 - y), (0, 0, 0))

image.save("DS8.png")