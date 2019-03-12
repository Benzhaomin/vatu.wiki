```
alias fps='export GALLIUM_HUD="fps+frametime,shader-clock+memory-clock,sensors_volt_cu-amdgpu-pci-0b00.vddgfx+sensors_pow_cu-amdgpu-pci-0b00.power1,temperature"'`

$ fps
$ glxgears
```

* Average: 128.48 Frames Per Second
* 220W
* 1500ghz 1.2
* 945mhz  1.35

* https://www.phoronix.com/scan.php?page=news_item&px=Linux-4.20-Increase-AMD-GPU-TDP
* https://github.com/BoukeHaarsma23/WattmanGTK
* https://github.com/sibradzic/amdgpu-clocks
* https://github.com/marazmista/radeon-profile
* https://wiki.archlinux.org/index.php/Fan_speed_control#fancontrol
* https://www.reddit.com/r/Amd/comments/8weeln/you_can_undervolt_vegas_in_linux_now/
* https://www.reddit.com/r/Amd/comments/agwroj/how_to_overclock_your_amd_gpu_on_linux/
* https://www.reddit.com/r/Amd/comments/aczo8h/vega_64_undervolting_in_linux/
* https://www.reddit.com/r/Amd/comments/a3ts41/linux_fan_controlundervoltoverclock_scripts_for/
* https://www.reddit.com/r/linux_gaming/comments/a3tx46/linux_fan_controlundervoltoverclock_scripts_for/


https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/amd/amdgpu/amdgpu_pm.c#L472

```
cat /sys/class/drm/card0/device/hwmon/hwmon3/power1_cap
cat /sys/class/drm/card0/device/pp_dpm_mclk
cat /sys/class/drm/card0/device/pp_dpm_sclk

echo '220000000' | sudo tee -a /sys/class/drm/card0/device/hwmon/hwmon3/power1_cap
echo 'manual' | sudo tee -a /sys/class/drm/card0/device/power_dpm_force_performance_level
echo 's 5 1620 1040' | sudo tee -a /sys/class/drm/card0/device/pp_od_clk_voltage
echo 's 6 1620 1040' | sudo tee -a /sys/class/drm/card0/device/pp_od_clk_voltage
echo 's 7 1620 1040' | sudo tee -a /sys/class/drm/card0/device/pp_od_clk_voltage
echo 'm 2 1050 1040' | sudo tee -a /sys/class/drm/card0/device/pp_od_clk_voltage
echo 'm 3 1050 1040' | sudo tee -a /sys/class/drm/card0/device/pp_od_clk_voltage
echo 'c' | sudo tee -a /sys/class/drm/card0/device/pp_od_clk_voltage
```