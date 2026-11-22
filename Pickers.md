# Pickers

## Date Picker
### Sample DatePicker

```swift
var birthdate = Date()
...
{
    DatePicker("Birthday", selection: $birthdate, displayedComponents: .date)
}
```

### Extension Custom DatePicker with range, i.e. 18 years old only
```swift
extension Date {   
    var eighteenYearsAgo: Date {
        Calendar.current.date(byAdding: .year, value: -18, to: Date())!
    }        
    var oneHundredTenYearsAgo: Date {
        Calendar.current.date(byAdding: .year, value: -110, to: Date())!
    }
}
```
Sample Use:
```swift
    DatePicker("Birthday",
                selection: $accountViewModel.user.birthdate,
                in: Date().oneHundredTenYearsAgo...Date().eighteenYearsAgo,
                displayedComponents: .date)
```