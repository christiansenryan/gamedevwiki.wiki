Welcome to Gamedev Wiki!

This is a place where I gather explanations and examples of systems that are used in game development.  The goal is to provide explanations and samples that are code-first and are not dependent on a specific platform or engine (such as Unity, Unreal, etc.).  Pages will contain text, diagrams, and code samples in order to help explain concepts.

For the purposes of this wiki, a Game will be assumed to be a simple program that runs an Update() method and a Draw() method in a continuous loop:

    public void GameLoop
    {
        while (true)
        {
            Update();
            Draw();
        }
    }