# FTC Programming Guides

[All projects](../../../README.md) · [Lessons](guides.md) · [Java examples](examples/README.md) · [Blocks illustrations](blocks.md) · [Results](results.md) · [Sources](sources.md) · [Portfolio](../../../../README.md)

As the programmer for FTC Team 3665, I’ve had to work through questions like how to check a motor direction or mix the controls for a mecanum drive. I chose and organized twelve Java lessons around questions like those, starting with a first OpMode and ending with path following and debugging. The eight example programs teach specific skills separately from our competition code.

[![Four-wheel mecanum chassis with the roller directions forming an X from above](media/drawings/mecanum-chassis.webp)](05-mecanum.md)

*Illustrative mecanum chassis. The roller directions form an X from above. In the [mecanum lesson](05-mecanum.md), I explain how four motor commands let the chassis move sideways or turn.*

<a id="at-a-glance"></a>
<a id="project-guide"></a>
<a id="background"></a>

## Approach

Each guide starts with a question and includes setup requirements, steps, a Blocks-style illustration and a test to try. Start with [setup](01-setup.md) and [telemetry](02-telemetry.md), or go to the [lesson index](guides.md) if you already have Java code running.

## Use this collection

1. Open a guide and check the hardware and software it uses. These lessons use Java and Android Studio, with FTC SDK 12.0.0. For pathing, the versions are Pedro revhub 3.0.2 and tuning 1.0.3.
2. Open the linked Java file. Use GitHub’s **Download raw file** button or copy the code.
3. Add the file to the TeamCode Java source folder in an FTC Android Studio project. See the [Java examples](examples/README.md) for the exact path. Keep the filename equal to its public class name.
4. Set the hardware names and robot-specific settings. The Pedro example needs a configured and tuned Quickstart project with its pedro.Constants class.
5. Build, deploy and run the test described in the guide.

## Results and limits

All eight examples compiled with test doubles and passed 15 host-side control-flow checks. The next checks need the team’s actual SDK and Pedro dependencies in Android Studio and the matching robot hardware. Motor directions, servo travel, odometry settings and tuning values depend on the robot. The [test details](results.md) explain what the existing checks cover.

## Next steps

I’d like to build these examples in the team’s FTC project, try each one on matching hardware and record what changes our robot needs.
