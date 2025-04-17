# About
Here all the events that the port/recreation contains are explained and what they are for, there are several camera events and other things, if someone wants to make remixes of some songs, this will be very useful to know how the events work and be able to use it correctly.

# camera events

### zoom cam
It is used to assign the camera zoom smoothly.

value 1: zoom

value 2: speed

### cam rotate
It is used to rotate the camera.

value 1: rotation

value 2: speed

### cam set char
It is used to change which character the camera is focused on.

value 1: character (boyfriend, dad, gf)

### cam speed

It is used to change the camera speed

value 1: speed

# HUD events

### hud alpha
Used to change the transparency of the HUD

Value 1: transparency

Value 2: speed

### hud bounce
It is used to make the HUD jump with the rhythm of the music

Value 1: jump height

Value 2: jump drop

### hud bounce dynamic
It is used to make the HUD move sideways with the rhythm of the music.

# other events

### alpha dad
It is used to change the transparency of the opponent with a smooth transition.

Value 1: transparency

Value 2: speed

### alpha spot light
It is used to change the transparency of the light source with a soft tradition

Value 1: transparency

Value 2: speed

### darkness
It is used to control the transparency of the dark layer (used in Bambi week)

Value 1: transparency

Value 2: speed

### dialogue
It is used to create subtitles/dialogues

Value 1: ID text (dialogues_song/YOUSONG.json)

Value 2: Speed

### eyesores
It is used to activate the crazy colors shader (I don't know what it's actually called)

value 1: on/of

### flash
It is used to create a flash

value 1: speed

value 2: color hex (optional)

### health drain
It serves so that for each note that the opponent gives, life is drained

value 1: drain (example: -0.02)

# song events

### polygonized end
It is used to activate the end of polygonized

### events splitathon
It is used to activate several events in a splitathon

value 1: event in question

You must set specific things to the value 1 for the events to fire:

value 1 = dave_achievement:

Activates Dave's achievement in Splitathon if the player has less than 10 misses

value 1 = bambi_icon:

makes the Bambi icon appear

value 1 = bambi_idle:

Change Dave's background animation to Bambi

value 1 = dave_happy:

Change the Bambi animation in the background to Happy Dave

value 1 = bambi_achievement:

Activates the Bambi achievement in splitathon if the player has fewer misses

value 1 = bambi_corn:

Change the animation of Happy Dave to Bambi eating corn