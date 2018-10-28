# Namespaces
Swoosh as a stand-alone library also comes with other utilities specific to but not limited to gaming.

## using namespace swoosh;
The basics

* class Activity
* class Segue
* class ActivityController
* class Timer

## using namespace swoosh::intent;
Aliases tucked away to make the library easier to use

* typename segue<_Segue_, _Duration_>::to<_Destination_>
* typename seconds
* typename milliseconds
* typename microseconds

## using namespace swoosh::game;
Game logic and utility functions to shorten SFML code

* function _bool_ doesCollide(_a_, _b_)
* function _double_ angleTo(_subject_, _target_)
* function _vector2_ normalize(_input_)
* function _vector2_ direction(_target_, _dest_)
* function void setOrigin(_sprite_, _fx_, _fy_) 
* function void setOrigin(_text_, _fx_, _fy_) 

## using namespace swoosh::ease;
Math that makes cool animations over time with little effort

* function _double_ linear(_elapsed_, _duration_, _exponent_)
* function _double_ wideParabola(_elapsed_, _duration_, _exponent_)

