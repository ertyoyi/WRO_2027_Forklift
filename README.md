# [Team Name] — WRO 2027 Autonomous Vehicle for Future Engineers

Hey! It's me, the creator of this repository. Here, we'll document the real challenges we face while participating in and building our model for WRO 2027.

---

# Table of Contents

1. [Introduction](#1-introduction)
   - [1.1 The Team](#11-the-team)
   - [1.2 Vision](#12-vision)
2. [Project Planning](#2-project-planning)
   - [2.1 Core Constraints](#21-core-constraints)
   - [2.2 Decision](#22-decision)
3. [Digital Simulation](#3-Digital-Simulation)
   - [3.1 First Rule Implimentation](#31-First-Rule-Implimentation)
   - [3.2 Random Crates and drop off](#32-Random-Crates-and-drop-off)
---

## 1. Introduction

We are team **[Team Name]**, competing in the WRO 2027 **Future Engineers** category. This is our first time competing in WRO.

### 1.1 The Team

<!-- {An Image Will Be Here} -->

| **Name of the Partner** | **Designation** | **Grade** | **Role in the Group** |
| :--- | :--- | :--- | :--- |
| **Adult Name** | **Coach** | N.A. | Guides strategy and competition rules, reviews safety and testing plans, and helps keep the team organized. |
| **Student Name** | **Partner 1** | 9 | Software, vision logic, digital simulation, and GitHub documentation. |
| **Student Name** | **Partner 2** | 9 | Mechanical chassis, wiring, power distribution, and physical assembly. |

### 1.2 Vision

As a first-time WRO team, our goal is to build a reliable, modular autonomous robot from scratch rather than relying on off-the-shelf kits. We want to understand every layer of our machine—from power safety and wiring to low-level motor control and onboard computer vision—so our design is easy to debug, improve, and document openly for other students.

---

## 2. Project Planning

Based on official clues about the upcoming WRO season theme, the next competition focuses on a **smart warehouse**—involving crates being picked up and dropped off in designated sectors or areas based on visual/environmental cues.

### 2.1 Core Constraints

**We faced several difficulties early on while figuring out how to plan and simulate the core smart warehouse concept under our constraints:**

- **Limited Component Library & Hardware Access:** We currently lack a ready-made library of robotics components (chassis parts, specialized sensors, mounts, and spare electronics) for rapid physical prototyping and testing.
- **Zero-Rupee Prep Phase:** No hardware or registration spending until the official **WRO India 2027** rules are released (January 15, 2027).
- **Limited Budget for Hardware, Software & Registration:** Our budget cannot be wasted on expensive or unnecessary parts; every rupee has to be justified before purchasing.
- **Allotting Budget for Registration:** Based on previous seasons' rules requiring **₹20,000 INR** for registration, setting aside that amount upfront has been a major challenge.

### 2.2 Decision

Because of the constraints listed above—especially our limited component library and zero-rupee prep phase—we decided to **build and test the robot digitally on a PC first** before purchasing any physical hardware.

By creating a lightweight browser-based simulation, we can test our smart warehouse logic, navigation rules, and crate-handling strategy directly on our computer without spending money or risking hardware damage early on.

---

## 3. Digital Simulation

We knew that we would be creating a website for the digital simulation, so we started with the basic rules and core simulation loop first.

### 3.1 First Rule Implimentation

We built our initial simulation around one core rule: **if there is a crate, the vehicle moves to that crate, picks it up, and drops it off in its designated sector.** 

![First Rule Implementation Simulation](./images/First%20Rule%20Implementation%20photo.png)



This is a simple UI with options like **Auto Drive** and **Reset Floor** and the placement of crates and drop-off area were pre-placed where **orange boxes** represent crates and **green area** marks drop off area.

''' 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>WRO 2027 — Clean Digital Simulation Start</title>
  <style>
    body {
      font-family: system-ui, sans-serif;
      background: #111827;
      color: #f3f4f6;
      margin: 0;
      padding: 20px;
    }
    .panel {
      max-width: 1040px;
      margin: auto;
      background: #1f2937;
      padding: 20px;
      border-radius: 10px;
    }
    .controls {
      display: flex;
      gap: 10px;
      margin-bottom: 12px;
    }
    button {
      border: none;
      padding: 9px 14px;
      border-radius: 6px;
      cursor: pointer;
      font-weight: 600;
      font-size: 14px;
      color: #fff;
    }
    button.off {
      background: #374151;
    }
    button.on {
      background: #059669;
    }
    button.reset {
      background: #2563eb;
    }
    button.reset:hover {
      background: #1d4ed8;
    }
    canvas {
      display: block;
      width: 100%;
      max-width: 1000px;
      height: 520px;
      background: #0f172a;
      border: 1px solid #334155;
      border-radius: 8px;
    }
  </style>
</head>
<body>
  <div class="panel">
    <div class="controls">
      <button id="autoBtn" class="off">Auto Mode: OFF</button>
      <button id="resetBtn" class="reset">Reset Floor</button>
    </div>

    <canvas id="floor" width="1000" height="520"></canvas>
  </div>

  <script>
    const canvas = document.getElementById('floor');
    const ctx = canvas.getContext('2d');

    let autoMode = false;
    let carried = false;
    let delivered = false;

    const dropSector = { x: 800, y: 210, w: 110, h: 100 };
    const crate = { x: 520, y: 236, w: 48, h: 48 };

    const robot = {
      x: 130,
      y: 238,
      w: 56,
      h: 44,
      angle: 0,
      speed: 2.2,
      turnSpeed: 0.08
    };

    function resetFloor() {
      autoMode = false;
      carried = false;
      delivered = false;

      robot.x = 130;
      robot.y = 238;
      robot.angle = 0;

      crate.x = 520;
      crate.y = 236;

      const btn = document.getElementById('autoBtn');
      btn.textContent = 'Auto Mode: OFF';
      btn.className = 'off';
    }

    document.getElementById('autoBtn').addEventListener('click', () => {
      autoMode = !autoMode;
      const btn = document.getElementById('autoBtn');
      btn.textContent = autoMode ? 'Auto Mode: ON' : 'Auto Mode: OFF';
      btn.className = autoMode ? 'on' : 'off';
    });

    document.getElementById('resetBtn').addEventListener('click', resetFloor);

    function normalizeAngle(a) {
      while (a > Math.PI) a -= Math.PI * 2;
      while (a < -Math.PI) a += Math.PI * 2;
      return a;
    }

    function moveToward(targetX, targetY, reachDist) {
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>WRO 2027 — Clean Digital Simulation Start</title>
  <style>
    body {
      font-family: system-ui, sans-serif;
      background: #111827;
      color: #f3f4f6;
      margin: 0;
      padding: 20px;
    }
    .panel {
      max-width: 1040px;
      margin: auto;
      background: #1f2937;
      padding: 20px;
      border-radius: 10px;
    }
    .controls {
      display: flex;
      gap: 10px;
      margin-bottom: 12px;
    }
    button {
      border: none;
      padding: 9px 14px;
      border-radius: 6px;
      cursor: pointer;
      font-weight: 600;
      font-size: 14px;
      color: #fff;
    }
    button.off {
      background: #374151;
    }
    button.on {
      background: #059669;
    }
    button.reset {
      background: #2563eb;
    }
    button.reset:hover {
      background: #1d4ed8;
    }
    canvas {
      display: block;
      width: 100%;
      max-width: 1000px;
      height: 520px;
      background: #0f172a;
      border: 1px solid #334155;
      border-radius: 8px;
    }
  </style>
</head>
<body>
  <div class="panel">
    <div class="controls">
      <button id="autoBtn" class="off">Auto Mode: OFF</button>
      <button id="resetBtn" class="reset">Reset Floor</button>
    </div>

    <canvas id="floor" width="1000" height="520"></canvas>
  </div>

  <script>
    const canvas = document.getElementById('floor');
    const ctx = canvas.getContext('2d');

    let autoMode = false;
    let carried = false;
    let delivered = false;

    const dropSector = { x: 800, y: 210, w: 110, h: 100 };
    const crate = { x: 520, y: 236, w: 48, h: 48 };

    const robot = {
      x: 130,
      y: 238,
      w: 56,
      h: 44,
      angle: 0,
      speed: 2.2,
      turnSpeed: 0.08
    };

    function resetFloor() {
      autoMode = false;
      carried = false;
      delivered = false;

      robot.x = 130;
      robot.y = 238;
      robot.angle = 0;

      crate.x = 520;
      crate.y = 236;

      const btn = document.getElementById('autoBtn');
      btn.textContent = 'Auto Mode: OFF';
      btn.className = 'off';
    }

    document.getElementById('autoBtn').addEventListener('click', () => {
      autoMode = !autoMode;
      const btn = document.getElementById('autoBtn');
      btn.textContent = autoMode ? 'Auto Mode: ON' : 'Auto Mode: OFF';
      btn.className = autoMode ? 'on' : 'off';
    });

    document.getElementById('resetBtn').addEventListener('click', resetFloor);

    function normalizeAngle(a) {
      while (a > Math.PI) a -= Math.PI * 2;
      while (a < -Math.PI) a += Math.PI * 2;
      return a;
    }

    function moveToward(targetX, targetY, reachDist) {
      const cx = robot.x + robot.w / 2;
      const cy = robot.y + robot.h / 2;
      const dx = targetX - cx;
      const dy = targetY - cy;
      const dist = Math.hypot(dx, dy);
      const desired = Math.atan2(dy, dx);
      const diff = normalizeAngle(desired - robot.angle);

      if (Math.abs(diff) <= robot.turnSpeed) {
        robot.angle = desired;
      } else {
        robot.angle = normalizeAngle(robot.angle + Math.sign(diff) * robot.turnSpeed);
      }

      if (dist > reachDist) {
        robot.x += Math.cos(robot.angle) * robot.speed;
        robot.y += Math.sin(robot.angle) * robot.speed;
        return false;
      }
      return true;
    }

    function update() {
      if (!autoMode || delivered) return;

      if (!carried) {
        const ccx = crate.x + crate.w / 2;
        const ccy = crate.y + crate.h / 2;
        if (moveToward(ccx, ccy, 36)) {
          carried = true;
        }
      } else {
        const dcx = dropSector.x + dropSector.w / 2;
        const dcy = dropSector.y + dropSector.h / 2;
        crate.x = robot.x + robot.w / 2 + Math.cos(robot.angle) * 26 - crate.w / 2;
        crate.y = robot.y + robot.h / 2 + Math.sin(robot.angle) * 26 - crate.h / 2;

        if (moveToward(dcx, dcy, 34)) {
          crate.x = dcx - crate.w / 2;
          crate.y = dcy - crate.h / 2;
          carried = false;
          delivered = true;
          autoMode = false;
          const btn = document.getElementById('autoBtn');
          btn.textContent = 'Auto Mode: OFF';
          btn.className = 'off';
        }
      }
    }

    function draw() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      // Safe grid background
      ctx.strokeStyle = '#1e293b';
      ctx.lineWidth = 1;
      for (let x = 0; x < canvas.width; x += 40) {
        ctx.beginPath();
        ctx.moveTo(x, 0);
        ctx.lineTo(x, canvas.height);
        ctx.stroke();
      }
      for (let y = 0; y < canvas.height; y += 40) {
        ctx.beginPath();
        ctx.moveTo(0, y);
        ctx.lineTo(canvas.width, y);
        ctx.stroke();
      }

      // Drop sector
      ctx.strokeStyle = '#34d399';
      ctx.fillStyle = 'rgba(16, 185, 129, 0.14)';
      ctx.lineWidth = 2;
      ctx.fillRect(dropSector.x, dropSector.y, dropSector.w, dropSector.h);
      ctx.strokeRect(dropSector.x, dropSector.y, dropSector.w, dropSector.h);

      // Crate
      ctx.fillStyle = delivered ? '#059669' : '#d97706';
      ctx.strokeStyle = '#fbbf24';
      ctx.lineWidth = 2;
      ctx.fillRect(crate.x, crate.y, crate.w, crate.h);
      ctx.strokeRect(crate.x, crate.y, crate.w, crate.h);

      // Vehicle
      const cx = robot.x + robot.w / 2;
      const cy = robot.y + robot.h / 2;
      ctx.save();
      ctx.translate(cx, cy);
      ctx.rotate(robot.angle);

      ctx.fillStyle = '#38bdf8';
      ctx.fillRect(-robot.w / 2, -robot.h / 2, robot.w, robot.h);

      ctx.fillStyle = '#cbd5e1';
      ctx.fillRect(robot.w / 2, -robot.h / 2 + 6, 16, 6);
      ctx.fillRect(robot.w / 2, robot.h / 2 - 12, 16, 6);
      ctx.restore();
    }

    function loop() {
      update();
      draw();
      requestAnimationFrame(loop);
    }

    requestAnimationFrame(loop);
  </script>
</body>
</html>
'''

---

### 3.2 Random Crates and drop off
