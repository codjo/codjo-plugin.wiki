### Modification et/ou utilisation de la configuration des plugins 

Pour configurer ou utiliser la configuration d'un plugin on utilise le mécanisme d'injection des dépendances de picocontainer.
On déclare un plugin (MyCustomizerPlugin) dont le constructeur a en paramètre l'instance du plugin à configurer (InternationalizationGuiPlugin).

```java
MyCore myCore = new MyCore();

myCore.addPlugin(InternationalizationGuiPlugin.class)
myCore.addPlugin(MyCustomizerPlugin.class);
...
```

```java
MyCustomizerPlugin
public class MyCustomizerPlugin extends AbstractApplicationPlugin implements ApplicationPlugin {

  public MyCustomizerPlugin(InternationalizationGuiPlugin i18nPlugin ...) {
    ...
    //Configuration du plugin i18n
    ErrorDialog.setTranslationBackpack(i18nPlugin.getConfiguration().getTranslationManager(),
                                       i18nPlugin.getConfiguration().getTranslationNotifier());
    ...
  }
```

{anchor:MainBehaviour}
### MainBehaviour
It is available in ```ApplicationCore```.

```java
interface MainBehaviour {
    void execute(String... args) throws Exception;
}
```
```MainBehaviour``` specifies the code to be executed for starting the core.

An easy way to execute it is by calling ```core.executeMainBehaviour(String... args)```.
