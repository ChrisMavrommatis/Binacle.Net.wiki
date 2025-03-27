Using presets in Binacle.Net is highly beneficial, especially if your bin configurations remain constant. Instead of including bin definitions in every request, you can define them once and reuse them efficiently.

> [!Caution] 
>
> While Binacle.Net assumes the use of centimeters, you can use any measurement system as long as the dimensions are integers and consistent across bins and items.

## 🛠️ Configuration
Presets are stored in the `Presets.json` file.


**Default configuration:**
```json
{
  "PresetOptions": {
    "Presets": {
      "rectangular-cuboids": {
        "Bins": [
          { "ID": "Small", "Length": 60, "Width": 40, "Height": 10 },
          { "ID": "Medium", "Length": 60, "Width": 40, "Height": 20 },
          { "ID": "Large", "Length": 60, "Width": 40, "Height": 30 }
        ]
      },
      "perfect-cubes": {
        "Bins": [
          { "ID": "Small", "Length": 10, "Width": 10, "Height": 10 },
          { "ID": "Medium", "Length": 20, "Width": 20, "Height": 20 },
          { "ID": "Large", "Length": 30, "Width": 30, "Height": 30 }
        ]
      },
      "sample": {
        "Bins": [
          { "ID": "Small", "Length": 62, "Width": 45, "Height": 8 },
          { "ID": "Medium", "Length": 62, "Width": 45, "Height": 17 },
          { "ID": "Large", "Length": 62, "Width": 45, "Height": 36 }
        ]
      }
    }
  }
}
```

You can modify the presets using **Production Overrides** by creating a `Presets.Production.json` file.

For more information on this refer to the [Configuration](Configuration#%EF%B8%8F-overriding-configuration) page.

However, unlike other configurations, presets are rarely modified incrementally. In most cases, it’s best to override the entire file instead of making selective changes.

- 📁 Location: `/app/Config_Files` 
- 📌 Full Path: `/app/Config_Files/Presets.json`

## 🔄 Overriding Presets
Below is an example of how to override the presets in Docker using a bind mount.

**Step 1: Download and Modify the Presets File** <br>
Download the [Presets.json](https://github.com/ChrisMavrommatis/Binacle.Net/blob/main/src/Binacle.Net.Api/Config_Files/Presets.json) file, and modify it according to your requirements.

**Step 2: Use a Bind Mount to Override Presets** <br>
Replace the default `Presets.json` file located at `/app/Config_Files/Presets.json` with your customized version.

There are two ways to achieve this locally using Docker:

### 🖥️ Option 1: Command Line
1. Place your updated `Presets.json` file anywhere on your system.
2. Open your terminal and navigate to the directory containing your `Presets.json` file.
3. Run the following command:

```bash
docker run --name binacle-net -p 8080:8080 -e SWAGGER_UI=True -v $(pwd)/Presets.json:/app/Config_Files/Presets.json:ro binacle/binacle-net:latest
```

> [!Tip]
>
> If you are running under **Windows** replace `$(pwd)` with `%cd%`, so the command looks like this:

```cmd
docker run --name binacle-net -p 8080:8080 -e SWAGGER_UI=True -v %cd%/Presets.json:/app/Config_Files/Presets.json:ro binacle/binacle-net:latest
```

> [!Note]
>
> Since we are using a bind mount for a single file, the full path must be provided.


### 📝 Option 2: Docker Compose
- Create a Docker Compose file (`compose.yaml`) if you don’t already have one.
- Place the modified `Presets.json` file in the same directory as your compose.yaml.
- Navigate to the directory and run:

```bash
docker compose up
```

**Docker Compose File Template**

> [!Note]
> Using the long syntax in the Docker Compose file allows you to specify a relative path rather than an absolute one.

```yaml
services:
  binacle-net:
    image: binacle/binacle-net:latest
    ports:
      - "8080:8080"
    volumes:
      - type: bind
        source: ./Presets.json
        target: /app/Config_Files/Presets.json
        read_only: true
    environment:
      - SWAGGER_UI=True
```

