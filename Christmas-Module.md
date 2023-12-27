The Christmas Module is a funny experiment to learn more about the Discord.py API.

The Module should count down the days to next Christmas in a Channel.

To Count down, I use the [tasks](https://discordpy.readthedocs.io/en/v2.3.2/ext/tasks/index.html?highlight=tasks) component of discord.ext.

```python
import datetime
from discord.ext import commands, tasks

utc = datetime.timezone.utc

# If no tzinfo is given then UTC is assumed.
time = datetime.time(hour=8, minute=30, tzinfo=utc)

class MyCog(commands.Cog):
    def __init__(self, bot):
        self.bot = bot
        self.my_task.start()

    def cog_unload(self):
        self.my_task.cancel()

    @tasks.loop(time=time)
    async def my_task(self):
        print("My task is running!")
``` 