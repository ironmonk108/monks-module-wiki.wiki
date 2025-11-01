[[https://foundryvtt.com/article/lighting/]]

To get light attributes, open the console with the `F12` key and type `canvas.scene.lights` in and hit `enter`. 

Dig down until you get to the `config` section; light specific attributes will be `config.whatever`.

If you have [[Mass Edit|https://foundryvtt.com/packages/multi-token-edit/]] installed, you can instead use `canvas.lighting.controlled[0]` to get the attributes from your selected light.

Example: light color below would `config.color`.

The screenshot below **_will not_** be kept up to date, it is just an example. Be sure to check the attributes in your version of Foundry.

[[https://github.com/ironmonk88/monks-module-wiki/blob/ec56c4c2bea51fa2a13cb4b8ba0f221a0c12afe8/Core_Foundry/Entity_Data_Paths/Console_Data_Lights.png]]

# Page Last Updated
* Foundry 12.327