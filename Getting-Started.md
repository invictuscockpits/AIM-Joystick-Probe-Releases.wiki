# Getting Started

## Requirements

- Windows
- A connected controller — joystick, throttle, gamepad, or an AIM Ghost Joystick

## Run it

Download the latest build, unzip it, and run **AIM Joystick Probe**.

> Running from source instead? Install the dependencies and launch:
>
> ```
> pip install -r requirements.txt
> python run.py
> ```

## The window at a glance

![The main window](images/main-window.png)

- **Sidebar** — your connected controllers. Click one to select it; the selected
  device's name turns **green**. Plug a controller in and it appears
  automatically.
- **X / Y pad** — the first two axes plotted as a moving dot, like a radar scope.
- **Axes** — every axis with its live position, using the familiar joy.cpl names
  (X Axis, Y Axis, Z Axis, X/Y/Z Rotation, Sliders).
- **POV Hats** — each hat shown as a direction pad.
- **Buttons** — every button; each lights green when pressed.

At the bottom of the sidebar are **Visit Wiki** and **Report an Issue** links.
