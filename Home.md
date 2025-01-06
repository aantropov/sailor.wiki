# Sailor Engine
Welcome to the Sailor Engine wiki!

## <a name="Concept"></a> Concept
**Sailor** is a designed engine that emphasizes usability for both engine and gameplay programmers. While the engine editor is currently in a draft state, the project boasts a range of features that streamline development.

Adhering to `Unity's` ideology, `Sailor` employs strategies such as Asset Management, GameObjects, and Components. Furthermore, it offers a hot reload for assets, including tracking of outdated shader permutations. Gameplay code, written in `C++`, easily aligns with ECS or Components (single responsibility) approaches. Multithreading is available in game code, and the game instance's memory is tracked by explicit allocators.

The high-level rendering utilizes FrameGraph, mirroring the approach of the `Frostbite` engine. Lighting is calculated using Tile-Based Forward Rendering (Forward+), with the overall renderer designed around the concept of parallelism. Compute shaders are heavily utilized for general graphics calculations.

The coding standard mirrors that of `CryEngine`, with the contract of containers drawing inspiration from `Unreal Engine`. The codebase aligns with the belief that C++ code should be simultaneously readable and highly optimized. Templates are employed where they resolve issues, and overall, the code is somewhat simplified. Additionally, the Task's contract resembles that of C#'s Tasks.

### <a name="Why"></a> Why?
Why is the engine named '**Sailor**'?
- **Sailor**, as a tool, assists you in setting your game development voyage underway. **Sailor** is the best in shipping.

Why develop 'yet another renderer'?
- **Sailor** extends beyond a simple renderer. It's conceived as a comprehensive game engine and incorporates functionalities often overlooked in 'mere renderer' projects, such as Tasks, Hot reloading, Shader compilation & reflection, Material system, and Memory allocators.

Why write the fundamental code such as containers, window creation, etc. on your own?
- This decision was driven by technical and conceptual considerations.
