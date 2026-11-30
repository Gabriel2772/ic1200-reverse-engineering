# AI-Assisted Mechanical Reverse Engineering — IW8 IC1200

An independent mechanical reverse-engineering case study and interactive, browser-based 3D visualization of the IW8 IC1200 all-terrain hydraulic pallet truck (product code 10912).

## Project overview

I developed this project to explore how artificial intelligence can accelerate the reconstruction, documentation and visualization of existing mechanical assemblies. Using ChatGPT and Claude as engineering and coding assistants, I translated manufacturer references into a structured component model and an interactive web application.

Rather than recreate the assembly in a conventional CAD package such as SolidWorks solely for visual inspection, I chose a lightweight, self-contained HTML implementation. The goal is to communicate mechanical architecture and assembly relationships, not to replace engineering design or structural validation.

## Reverse-engineering workflow

1. **Reference collection:** review the manufacturer's product photographs, technical catalogue and published dimensions.
2. **Assembly decomposition:** identify the chassis, mast, fork carriage, lifting mechanism, steering system, wheels, axles and associated components.
3. **Dimensional reconstruction:** extract published dimensions and infer missing geometry from reference images and mechanical relationships. Treat inferred dimensions as estimates rather than verified manufacturing specifications.
4. **Component modelling:** define individual geometries, positions, identifiers, indicative materials and assembly relationships using JavaScript.
5. **Digital reassembly:** reconstruct the complete equipment in a common three-dimensional coordinate system, using millimetres.
6. **Interactive visualization:** implement a CAD-inspired interface with SVG rendering, view controls, component inspection, an exploded view and a bill of materials.

## Features

- Interactive 3D rotation, pan and zoom with mouse and touch controls.
- Assembled and adjustable exploded views.
- Component tree, individual part selection and isolation.
- Part identification, materials and quantities in a bill of materials (BOM).
- Illustrative fork-lifting motion and component callouts.
- Multiple view orientations and display styles.
- Responsive interface for desktop and mobile browsers.

## Technology

- HTML5 and CSS3
- Vanilla JavaScript
- Custom SVG-based 3D projection and rendering
- AI-assisted development with ChatGPT and Claude

The application is contained in a single `index.html` file and does not require a build step, server-side code or external JavaScript libraries. The current interface is in Brazilian Portuguese.

## Run locally

Download `index.html` and open it in a modern browser. To host it, publish the repository's root directory with GitHub Pages.

## Reference

- [IW8 — IC1200 all-terrain pallet truck](https://www.iw8.com.br/produto/transpaleteira-todo-terreno-ic1200.html)

## Engineering limitations

This is an illustrative reverse-engineering model, not an official IW8 design, certified CAD model or manufacturing drawing. Component identifiers, material assumptions and some dimensions are reconstructed or estimated; they must not be treated as an official parts catalogue. No structural, hydraulic, fatigue, stability or load-capacity verification is claimed. Manufacturing or load-handling use requires verified measurements, an engineering design and professional validation.

## Author

José Gabriel do Amaral Basilio de Souza — [GitHub](https://github.com/Gabriel2772)

Independent portfolio project; not affiliated with or endorsed by IW8.
