# Example Usage (Python)

The `cloud-autopkg-runner` library can also be used programmatically within Python scripts, allowing for custom automation workflows. This page provides examples of common use cases.

## Verify Trust Info before Run

This script will verify trust info before it runs the recipe. This allows you to open a pull request to update the trust info if it fails. For simplicity, this example runs sequentially, not concurrently.

```python
import asyncio
import json
from pathlib import Path

from cloud_autopkg_runner import Recipe, Settings, logging_config

async def main() -> None:
    logger = logging_config.get_logger(__name__)
    settings = Settings()

    settings.cache_plugin = "s3"
    settings.cloud_container_name = "my_bucket_name"
    settings.cache_file = "path/to/my_metadata_cache.json"

    recipe_list_path = Path("/path/to/recipe_list.json")
    recipe_list = json.loads(recipe_list_path.read_text())

    for recipe_name in recipe_list:
        logger.info("Processing recipe: %s", recipe_name)
        recipe = Recipe(recipe_name)

        if await recipe.verify_trust_info():
            await recipe.run()
            # Code to Commit changes here
        else:
            await recipe.update_trust_info()
            # Code to Open a PR here


if __name__ == "__main__":
    asyncio.run(main())
```

## Concurrent Recipe Processing

This example demonstrates how to process multiple AutoPkg recipes concurrently, leveraging `asyncio.gather` for efficient execution. This significantly speeds up overall execution time, especially for I/O-bound tasks like network downloads.

```python
import asyncio
import json
from pathlib import Path

from cloud_autopkg_runner import Recipe, Settings, logging_config

logger = logging_config.get_logger(__name__)

async def process_single_recipe(recipe_path: Path) -> None:
    logger.info("Processing recipe: %s", recipe_path.name)
    recipe = Recipe(recipe_path)
    report = await recipe.run()

async def main() -> None:
    settings = Settings()
    settings.cache_plugin = "s3"
    settings.cloud_container_name = "my_bucket_name"
    settings.cache_file = "path/to/my_metadata_cache.json"

    recipe_list_path = Path("/path/to/recipe_list.json")

    # Assuming recipe_list.json contains a list of full paths to .recipe or .yaml files.
    recipe_paths = [Path(p) for p in json.loads(recipe_list_path.read_text())]

    logger.info("Initiating concurrent processing of %d recipes...", len(recipe_paths))

    # Create a list of coroutine objects
    tasks = [process_single_recipe(rp) for rp in recipe_paths]

    # Run all tasks concurrently. `asyncio.gather` waits for all to complete.
    await asyncio.gather(*tasks)

    logger.info("Recipe processing complete.")

if __name__ == "__main__":
    asyncio.run(main())
```
