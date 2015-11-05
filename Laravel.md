### Format a date mutator



```PHP
public function getBirthdateAttribute()
{
   return Carbon::parse($this->attributes['birthdate'])->format('d/m/Y');
}
```

```HTML
<span>TEST</span>
```