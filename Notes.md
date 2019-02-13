### 1) With virtual machine the `gpu_ray` sensor is NOT working - Gazebo crashes right after start

[link to discussion](http://answers.gazebosim.org/question/4734/gazebo-crashes-on-simulating-gpu_ray/)

*******

### 2) With native Ubuntu system, to change the sensor type from `ray` to `gpu_ray` the following files have to be changed:

* hokuyo_urg_04lx_ug01_laser.gazebo.xacro

* sick_tim551_laser.gazebo.xacro

* sick_tim561_laser.gazebo.xacro

* sick_tim571_laser.gazebo.xacro

(line 18) from:

`<sensor type="ray" name="${name}">`

to:

`<sensor type="gpu_ray" name="${name}">`
