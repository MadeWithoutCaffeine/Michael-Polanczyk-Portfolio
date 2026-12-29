# Gear Ratio and Torque Calculator

[All projects](../../README.md) · [Build story](build-log.md) · [Code illustrations](photos.md) · [Results](results.md) · [Sources](sources.md) · [Portfolio](../../../README.md)

In late September 2026, we worked on gear ratios in my Principles of Engineering class at CTC. I wanted to see what happened when I changed the gear sizes or how they connected, so I wrote a calculator in HTML, CSS and JavaScript. I used Google and Reddit when I needed help with the code or the math.

![A smaller 20-tooth spur gear meshes with a larger 40-tooth gear](media/drawings/gear-pair.webp)

*Illustration of a 20-tooth gear driving a 40-tooth gear for a 2:1 reduction.*

## Use the calculator

Open [Gear_Calculator.html](Gear_Calculator.html) on GitHub and select **Download raw file** to save a copy that works offline. Open the saved file in a browser, or **[use the live calculator](https://mp-engineering-portfolio.web.app/engineering/projects/gear-calculator/Gear_Calculator)**.

Try a 20-tooth gear driving a 40-tooth gear at 100 RPM. With an external mesh, the second gear turns at 50 RPM in the opposite direction.

![My gear calculator showing two meshed gears and a 50 RPM output](media/photos/calculator-example.webp)

*My calculator running the 20-tooth and 40-tooth example below.*

<a id="at-a-glance"></a>
<a id="project-guide"></a>
<a id="background"></a>

## Current status

The calculator handles two to nine gears using tooth counts or pitch diameters. You can join them with external meshes, shared shafts or uncrossed chains. The output for speed, direction and torque assumes no friction losses. The [calculation checks](results.md) passed. The [code illustrations](photos.md) show excerpts from the October 31 version.

## Next steps

I’d like to compare the predictions with a physical gear setup and record measurements and photos from that test.
