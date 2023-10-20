# Game Loop

A game loop is a continuous loop that runs an Update() method and a Draw() method.  Below is the simplest example of a game loop:

    public void GameLoop
    {
        while (true)
        {
            Update();
            Draw();
        }
    }

There are two main types of game loops:
* [Fixed Step](https://github.com/christiansenryan/gamedevwiki/wiki/Fixed-Step) - the loop processes equal intervals of game time
* [Variable Step](https://github.com/christiansenryan/gamedevwiki/wiki/Variable -Step) - the loop processes varying intervals of game time