For the most part, the `Bittleet` communication protocol is similar to the [OpenCat protocol](https://bittle.petoi.com/4-configuration#4-3-arduino-ide-as-an-interface).

## Basic Commands

Basic commands are single character commands.

| Command | Function                      |
|:-------:|:------------------------------| 
|  `h`    | Show Help                     |
|  `j`    | Show joint angles             |
|  `d`    | Shut down servos              |
|  `p`    | Pause current action          |
|  `g`    | Disable gyroscopic correction |
|  `a`    | Abandon calibration           |
|  `s`    | Save calibration              |
|  `r`    | Reset board                   |

## Motion Commands

Motion commands are dual character commands.

| Command | Function                      |
|:-------:|:------------------------------| 
|  `kF`   | Move forward                  |
|  `kL`   | Move left                     |
|  `kR`   | Move right                    |
|  `kB`   | Move backward                 |
|  `kb`   | Stop/stand                    |
|  `kv`   | Step on the spot              |
|  `kc`   | Move slow (crawl)             |
|  `kw`   | Move medium (walk)            |
|  `kt`   | Move fast (trot)              |
|  `ks`   | Sit                           |
|  `kT`   | Stretch                       |
|  `kh`   | Greeting (say hi)             |
|  `kp`   | Do pushups                    |
|  `ke`   | Fire hydrant mode             |
|  `kk`   | Check - look around           |
|  `kd`   | Play dead                     |
|  `kz`   | Servos to zero position       |


## Commands with arguments

Some commands take additional arguments. Arguments are always comma or space separated integers.

| Token | Parameters                               | Termination | Function                                        |
|:-----:|:-----------------------------------------|:-----------:|:------------------------------------------------| 
|  `c`  | `idx1, ang1, ... idxN, angN`             |    `\n`     | Adjust calibration for selected servo(s)        |
|  `m`  | `idx1, ang1, ... idxN, angN`             |    `\n`     | Move servos (sequentially when more than one)   |
|  `M`  | `idx1, ang1, ... idxN, angN`             |    `\n`     | Move servos (simultaneously when more than one) |
|  `u`  | `N, inc`                                 |    `\n`     | Meow `N` times, larger value of `inc` results in a faster meow. |
|  `b`  | `note, duration`                         |    `\n`     | Beep with `note` for `duration` milliseconds    |
