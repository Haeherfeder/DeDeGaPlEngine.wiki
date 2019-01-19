the "sourcecode":

    public interface IPluginManager {
	void showVisualMessage(String message);
	void DisableGameWindow();
	void setPosition(String Position);
	void sendPluginGameWindowStart(String Position, String plugin) throws IOException;
	void setLocalProperty(String key, String value) throws IOException;
	String getLocalProperty(String key) throws IOException;
    }

the tasks/methods:

    void showVisualMessage(String message);
        print a message in the shell;
    void DisableGameWindow();
        nothing yet; should disable the normal GameWindow for this Position for this Game, that you can take over this position
    void setPosition(String Position);
        Start the Position, to make a new Story, with something random, to reenter a session after closing the Game, or end a game because he/she needed to long for something
    void sendPluginGameWindowStart(String Position,String plugin) throws IOException;
        send the GameWindowStart to the other Plugins,plugin "Main" is used from the Engine
    void setLocalProperty(String key, String value) throws IOException;
        is used to set a property in the config/config.xml
    String getLocalProperty(String key) throws IOException;
        is used to get a value from config/config.xml