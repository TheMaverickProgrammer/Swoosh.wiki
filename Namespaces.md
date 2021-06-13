Swoosh library also comes with other utilities specifically to add polish to your SFML applications

## using namespace swoosh;
The basics

* class [Activity](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/Activity.h)
* class [Segue](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/Segue.h)
* class [CopyWindow](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/ActivityController.h#L703)
* class [ActivityController](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/ActivityController.h)
* class [Timer](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/Timer.h)

ActionList and useful action item types

* class [ActionList](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/ActionList.h#L68)
* class [ActionItem](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/ActionList.h#L11)
* class [BlockingActionItem](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/ActionList.h#L40)
* class [ClearPreviousActions](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/ActionList.h#L187)
* class [ClearAllActions](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/ActionList.h#L226)
* class [ConditionalBranchListAction](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/ActionList.h#L266)

## using namespace swoosh::ease
Math that makes cool animations over time with little effort

Each function returns a value from 0 -> 1.0 and case to type _T_

* function [_T_ linear(_elapsed_, _duration_, _exponent_)](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/Ease.h#L28)
* function [_T_ inOut(_elapsed_, _duration_)](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/Ease.h#L48)
* function [_T_ wideParabola(_elapsed_, _duration_, _exponent_)](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/Ease.h#L65)
* function [_T_ bezierPopIn(_elapsed_, _duration_)](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/Ease.h#L91)
* function [_T_ bezierPopOut(_elapsed_, _duration_)](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/Ease.h#L115)
* function [_T_ sinuoidBounceOut(_elapsed_, _duration_)](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/Ease.h#L139)
* function [_T_ wane(_elapsed_, _duration_, _factor_)](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/Ease.h#L160)
 
## using namespace swoosh::types*
Aliases tucked away to make the library easier to use

* typename segue<_Segue_, _Duration_>::to<_Destination_>
* typename seconds
* typename milliseconds
* typename microseconds
* enum direction { left, right, up, down };

## using namespace swoosh::glsl
Built-in shader effects you can use in your SFML apps or create custom segue effects

Also exports the `GLSL(version, shader)` macro that makes it easy to write shaders [directly into your source files](https://github.com/TheMaverickProgrammer/Swoosh/wiki/Embed-GLSL). 

* class Shader
* class FastGausianBlur
* class Checkerboard
* class CircleMask
* class RetroBlit
* class CrossZoom
* class Morph
* class PageTurn
* class Pixelate
* class RadialCCW

Each shader object can [apply()](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/Shaders.h#L24) themselves directly onto a render surface 

Use `const sf::Shader& getShader() const` to [grab the shader info object](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/Shaders.h#L21) object and apply directly onto other sprites in your scene.

## using namespace swoosh::game;
Game logic and utility functions to shorten SFML code

* function [_bool_ doesCollide(_a_, _b_)](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/Game.h#L9)
* function [_double_ angleTo(_subject_, _target_)](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/Game.h#L24)
* function [_vector2_ normalize(_input_)](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/Game.h#L37)
* function [_vector2_ directionTo(_target_, _dest_)](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/Game.h#L45)
* function [void setOrigin(_sprite_, _fx_, _fy_)](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/Game.h#L52)
* function [void setOrigin(_text_, _fx_, _fy_)](https://github.com/TheMaverickProgrammer/Swoosh/blob/master/src/Swoosh/Game.h#L56)

---

*originally `namespace intent`. Changed in v1.2.3