# Variables 
* Use camelCase for variables
* Prefix underscores for private variables
* Adding a Variable without a private or public will have the same prefix as private variables

## Examples
```
 private Image _clockTimer
 [SerializeField] private TextMeshProUGUI _countdownText
```


# Enums
* Use PascalCase for enum names and values. You can place public enums outside of a class to make them global. Use a singular noun for the enum name.
```
public CustomerType customerType;


public enum CustomerType
{
    AVERAGE,
    ANNOYING,
    PATIENT,
    DRIVETHROUGH
}
```


# Classes
* PascalCase for classes 
* Prefix interface names with a capital “I”
```
public class LevelTimer : MonoBehaviour
{

}
```

# Functions
* PascalCase for Functions 
* Use camelCase for parameters.
* Methods returning bool should ask questions.
```
private IEnumerator CustomerBehavior(float waitTime)
    {
        while (waitTime > 0)
        {
            DecreaseSliderValue();
            if (hasBeenServed)
            {
                _animator.SetBool("Sit", true);
                currentState = CustomerStates.SERVED;
                Debug.Log("Customer received food!");
                break;
            }
            waitTime -= Time.deltaTime;
            yield return null;
        }
        
        if (!hasBeenServed && customerTimerSlider.value <= 0)
        {
            if (customerSO.customerType == CustomerType.ANNOYING)
            {
                Debug.Log("Customer got tired of waiting and left!");
                currentState = CustomerStates.LEAVING;
                customerWaypoints = _waypointToLeave.waypointToLeave;
                hasLeftAngry.Invoke();
                LeaveRestaurant();
            }
        }
    }
```
# Events
```
[SerializeField] private UnityEvent hasFinishedEating;
[SerializeField] private UnityEvent hasLeftAngry;

"Timer Script"
public static void RegisterCustomer(Customer customer)
    {
        if (_instance != null)
        {
            customer.HasLeftAngry.AddListener(_instance.ApplyPenalty);
        }
    }
```