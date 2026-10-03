
# 运行代码的说明

- 第 104 行和第 106 行允许用户保存此可视化的 GIF 和动画视频。
- 如果你将第 104 行运行为 GIF，可视化效果最佳，因为视频处理可能需要一段时间。

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.animation as animation
from matplotlib import cm
from mpl_toolkits.mplot3d import Axes3D
```

## 常数

```python
c0 = 3e8  # 真空中的光速
eps0 = 8.854e-12  # 真空介电常数
mu0 = 4 * np.pi * 1e-7  # 真空磁导率
```

## 仿真参数

```python
dx = 0.01  # 空间步长 (m)
dy = 0.01  # 空间步长 (m)
dt = 0.9 * dx / (c0 * np.sqrt(2))  # 时间步长 (s)
Lx = 2.0  # 计算域在 x 方向的长度 (m)
Ly = 2.0  # 计算域在 y 方向的长度 (m)
T = 1e-7  # 总仿真时间 (s)
Nx = int(Lx / dx)  # x 方向的空间步数
Ny = int(Ly / dy)  # y 方向的空间步数
Nt = int(T / dt)  # 时间步数
```

## 圆形介电介质的材料特性

```python
eps_r = np.ones((Nx, Ny))
sigma = np.zeros((Nx, Ny))
center_x = int(0.5 * Nx)
center_y = int(0.5 * Ny)
```

## 4 验证测试

工作的最重要部分是验证由 ChatGPT-4 生成的程序，并确保结果符合问题描述中所述问题的解决方案。

本工作的验证是通过将 FDTD 仿真结果与其他技术论文中呈现的结果进行比较，并通过自我验证来完成的。由 ChatGPT 生成的 FDTD 程序在集成开发环境（IDE）上运行。它生成电磁波传播的可视化，包括反射、折射和吸收，并与预期结果进行比较。比较涉及检查场分布的准确性以及随时间变化的能量守恒。

接下来，我将讨论通过匹配研究论文中的类似图表进行的验证。将 FDTD 仿真的结果与已确立的研究结果进行比较，以确保 ChatGPT 生成代码的准确性和有效性。

### 4.1 验证：图形化

在时间帧 `t = 1200` s 时的 FDTD 仿真结果与 [5] 中讨论的类似研究中观察到的结果非常吻合。对称性、波相互作用模式和边界条件都反映了 FDTD 程序生成的仿真的准确性。

来自 [5] 的图像显示了在时间帧 `t = 75` s 时平面波入射到介质圆柱体上的仿真，而图 5 是 FDTD 在时间帧 `t = 1200` s 时对高斯波的仿真。尽管波形和仿真参数不同，但两个结果都展示了与介质一致的相互作用，从而可以对波的反射和折射模式进行比较分析。

- **波相互作用模式：** 两个可视化都显示了两个明显的峰值，中间有一个谷值，表明与介质的波相互作用模式相似。
- **对称性：** 两个图像中的波传播都呈现对称性，表明介质属性和边界的建模是正确的。
- **边界条件：** 两个仿真都使用了吸收边界条件（PML），这从边缘没有反射波可以明显看出。

这些相似之处验证了所采用的 FDTD 仿真方法，并证实了其在模拟介质中电磁波相互作用的可靠性。

#### 4.1.1 验证：能量守恒分析

提示词有其自己的方法，通过下面讨论的能量守恒方法来验证它生成的程序。

图 6 中的图表显示了总电磁能量随时间的变化。图 7 中相应的快照直观地描绘了波在不同时间步与介质的相互作用。关键观察包括：

![](img/2c3862d08f86317d19b10d042ed1853d_221_0.png)

**图 5** 使用二维有限差分时域（FDTD）仿真在时间帧 `t = 1200` s 时生成的电场分量 `Ez` 的三维可视化。该图说明了电磁波在介质内的传播，展示了波在介质内反射和折射时的复杂相互作用。

![](img/2c3862d08f86317d19b10d042ed1853d_221_1.png)

**图 6** 二维 FDTD 仿真中总电磁能量随时间的变化。该图展示了计算域内的能量守恒，并验证了 FDTD 仿真随时间变化的准确性。

```python
radius = int(0.20 / dx)

for i in range(Nx):
    for j in range(Ny):
        if (i - center_x)**2 + (j - center_y)**2 <= radius**2:
            eps_r[i, j] = 30
            sigma[i, j] = 0.3

# Field arrays
Ez = np.zeros((Nx, Ny))
Hx = np.zeros((Nx, Ny))
Hy = np.zeros((Nx, Ny))

# Source parameters
source_position = (Nx // 4, Ny // 2)
pulse_width = 1e-10
f0 = 5e6  # Frequency (Hz)

# PML boundary conditions
pml_thickness = 20  # Number of cells in PML
sigma_max = 0.1  # Maximum conductivity in PML

def apply_pml(sigma, pml_thickness, sigma_max):
    for i in range(pml_thickness):
        sigma[i, :] = sigma_max * (pml_thickness - i) / pml_thickness
        sigma[-i-1, :] = sigma_max * (pml_thickness - i) / pml_thickness
        sigma[:, i] = sigma_max * (pml_thickness - i) / pml_thickness
        sigma[:, -i-1] = sigma_max * (pml_thickness - i) / pml_thickness

apply_pml(sigma, pml_thickness, sigma_max)

def update_fields(Ez, Hx, Hy, eps_r, sigma):
    # Update magnetic fields Hx and Hy
    Hx[:, :-1] -= (dt / mu0 / dy) * (Ez[:, 1:] - Ez[:, :-1])
    Hy[:-1, :] += (dt / mu0 / dx) * (Ez[1:, :] - Ez[:-1, :])

    # Update electric field Ez
    Ez[1:-1, 1:-1] += (dt / eps0 / eps_r[1:-1, 1:-1]) * (
        (Hy[1:-1, 1:-1] - Hy[:-2, 1:-1]) / dy -
        (Hx[1:-1, 1:-1] - Hx[1:-1, :-2]) / dx
    )

    # Apply conductivity for absorption
    Ez *= np.exp(-sigma * dt / eps0)

def run_simulation():
    frames = []
    for n in range(Nt):
        t = n * dt
        pulse = np.exp(-((t - 4 * pulse_width) ** 2) / (
            pulse_width ** 2)) * np.cos(2 * np.pi * f0 * t)
        Ez[source_position] += pulse
        update_fields(Ez, Hx, Hy, eps_r, sigma)
        if n % 10 == 0:
            frames.append(np.copy(Ez))
    return frames

def animate(frames, title):
    fig, ax = plt.subplots()
    def update(frame):
        ax.clear()
        im = ax.imshow(frame.T, cmap=cm.viridis, vmin=-0.01, vmax=0.01, animated=True)
        ax.set_title(title)
        return [im]
    ani = animation.FuncAnimation(fig, update, frames=frames,
        interval=50, blit=True)
    # Save as GIF using Pillow
    # ani.save("2D_FDTD_Simulation.gif", writer='pillow')
    # Save as MP4 video using ffmpeg
    # ani.save("2D_FDTD_Simulation.mp4", writer='ffmpeg')
    plt.show()
    return ani

def run_simulation_3D_plot():
    frames_1 = []
    time_frames = [100, 500, 1000, 1200]  # Time frames for capturing the results
    for n in range(Nt):
        t = n * dt
        pulse = np.exp(-((t - 4 * pulse_width) ** 2) / (
            pulse_width ** 2)) * np.cos(2 * np.pi * f0 * t)
        Ez[source_position] += pulse
        update_fields(Ez, Hx, Hy, eps_r, sigma)
        if n in time_frames:
            frames_1.append(np.copy(Ez))
    return frames_1

def plot_3d_surface(Ez, title):
    fig = plt.figure()
    ax = fig.add_subplot(111, projection='3d')
    X, Y = np.meshgrid(np.arange(Ez.shape[0]), np.arange(Ez.shape[1]))
    surf = ax.plot_surface(X, Y, Ez.T, cmap=cm.viridis, edgecolor='black')
    ax.set_title(title)
    ax.set_xlabel('X')
    ax.set_ylabel('Y')
    ax.set_zlabel('Electric Field (Vm$^{-1}$)')
    plt.show()

def calculate_energy(Ez, Hx, Hy, eps_r, dx, dy):
    electric_energy = 0.5 * eps0 * np.sum(eps_r * Ez**2) * dx * dy
    magnetic_energy = 0.5 * np.sum((Hx**2 + Hy**2) / mu0) * dx * dy
    total_energy = electric_energy + magnetic_energy
    return total_energy

def run_simulation_with_energy():
    energies = []
    for n in range(Nt):
        t = n * dt
        pulse = np.exp(-((t - 4 * pulse_width) ** 2) / (pulse_width ** 2)) * np.cos(2 * np.pi * f0 * t)
        Ez[source_position] += pulse
        update_fields(Ez, Hx, Hy, eps_r, sigma)
        if n % 10 == 0:
            energy = calculate_energy(Ez, Hx, Hy, eps_r, dx, dy)
            energies.append(energy)
    return energies

# Run the simulations and plotting
energies = run_simulation_with_energy()
plt.figure()
plt.plot(np.arange(0, Nt, 10) * dt, energies)
plt.xlabel('Time (s)')
plt.ylabel('Total Electromagnetic Energy (J)')
plt.title('Energy Conservation in 2D FDTD Simulation')
plt.grid(True)
plt.show()

# Run simulation and create animation, create 3D surface plots
frames = run_simulation()
frames_1 = run_simulation_3D_plot()
time_labels = [100, 500, 1000, 1200]
animate(frames, '2D FDTD Simulation of Gaussian Pulse')
for frame_1, label in zip(frames_1, time_labels):
    plot_3d_surface(frame_1, f'2D FDTD Simulation at T={label} s')
```
