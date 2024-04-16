[[https://foundryvtt.com/article/lighting/]]

To get light attributes, open the console with the `F12` key and type `canvas.scene.lights` in and hit `enter`. 

Dig down until you get to the `config` section; light attributes will be `config.whatever`.

If you have [[Select Tool Everywhere|https://foundryvtt.com/packages/select-tool-everywhere]] installed, you can instead use `canvas.lighting.controlled[0]` to get the attributes from your selected light.

[[https://github.com/ironmonk88/monks-module-wiki/blob/ec56c4c2bea51fa2a13cb4b8ba0f221a0c12afe8/Core_Foundry/Entity_Data_Paths/Console_Data_Lights.png]]