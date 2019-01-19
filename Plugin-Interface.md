Der "Quelltext":

public interface IPluginManager {
	void showVisualMessage(String message);
	void DisableGameWindow();
	void setPosition(String Position);
	void sendPluginGameWindowStart(String Position) throws IOException;
	void setLocalProperty(String key, String value) throws IOException;
	String getLocalProperty(String key) throws IOException;
}

Die einzelnen Befehle:
    void showVisualMessage(String message);
        print a message in the shell;
    void DisableGameWindow();
        nothing yet; should disable the normal disable the GameWindow for this Position