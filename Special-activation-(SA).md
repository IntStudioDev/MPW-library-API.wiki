# What is Special Activation or SA?
Special Activation (SA) - is an activation that is activated by default on the "H" button and is separate from the normal game activation. It is designed to activate 1 object under the cursor or several selected ones.

There are 2 types of activation:
* SpecialActivation - called 1 time as soon as the button is clicked.
* SpecialActivationContinuous - called while the button is holding.
  
# How to use?
To get started, add 2 interfaces to your code for convenient work.
```cs
public interface ISpecialActivation
{
	void SpecialActivation();
}
public interface ISpecialActivationContinuous
{
	void SpecialActivationContinuous(sbyte state);
}
```

## SpecialActivation
Add interface **ISpecialActivation** to your MonoBehaviour and implement it (add method _SpecialActivation()_ to it). That's all, now when the player hovers an object with this component and presses SA, this method will be called.

### Example
```cs
public class YourBehaviour : MonoBehaviour, ISpecialActivation
{
	public void SpecialActivation()
	{
		if (!enabled) //this is not required to be added, but it will be useful in the future.
		{
			return;
		}
		ModAPI.Notify($"Object {name} was specially activated.");
	}
}
```

## SpecialActivationContinuous
Add interface **ISpecialActivationContinuous** to your MonoBehaviour and implement it. The _state_ parameter indicates the activation stage.   
**All stages of activation:**  
0 - start, 1 time immediately when the button is down.  
1 - retention, while the button is holding.  
2 - end, 1 time after the button is up.  
  
To get the elapsed time since the last call (deltaTime), you need to use _ContinuousActivationBehaviour.DeltaTime_.

### Example
```cs
public class YourBehaviour : MonoBehaviour, ISpecialActivationContinuous
{
	public void SpecialActivationContinuous(sbyte state)
	{
		if (state == 0)
		{
			ModAPI.Notify($"Object {name} started being specifically activated continuously.");
		}
		else if (state == 1)
		{
			ModAPI.Notify($"Object {name} is being specifically activated continuously.");
		}
		else
		{
			ModAPI.Notify($"Object {name} stopped being specifically activated continuously.");
		}
	}
}
```