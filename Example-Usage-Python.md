# Example Usage

## Verify Trust Info before Run

This script will verify trust info before it runs the recipe. This allows you to open a pull request to update the trust info if it fails. For simplicity, this example runs sequentially, not concurrently.

```python
import asyncio
import json
from pathlib import Path

from cloud_autopkg_runner import Recipe, Settings, file_utils, logging_config

async def main() -> None:
    logger = logging_config.get_logger(__name__)
    settings = Settings()

    settings.cache_plugin = "s3"
    settings.cloud_container_name = "my_bucket_name"
    settings.cache_file = "path/to/my_metadata_cache.json"

    recipe_list_path = Path("/path/to/recipe_list.json")
    recipe_list = json.loads(recipe_list_path.read_text())

    await file_utils.create_dummy_files(recipe_list)

    for recipe_name in recipe_list:
        logger.info("Processing %s", recipe_name)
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
