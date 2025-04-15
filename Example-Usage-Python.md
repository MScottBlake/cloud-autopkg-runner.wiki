# Example Usage

## Verify Trust Info before Run

This script will verify trust info before it runs the recipe. This allows you to open a pull request to update the trust info if it fails. For simplicity, this example runs sequentially, not concurrently.

```python
import asyncio
import json
import logging
from pathlib import Path

from cloud_autopkg_runner.file_utils import create_dummy_files
from cloud_autopkg_runner.metadata_cache import MetadataCacheManager
from cloud_autopkg_runner.recipe import Recipe


async def main() -> None:
    logger = logging.getLogger(__name__)

    metatada_cache_path = Path("/path/to/metadata_cache.json")
    metadata_cache = await MetadataCacheManager.load(metatada_cache_path)

    recipe_list_path = Path("/path/to/recipe_list.json")
    recipe_list = json.loads(recipe_list_path.read_text())

    await create_dummy_files(recipe_list, metadata_cache)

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
