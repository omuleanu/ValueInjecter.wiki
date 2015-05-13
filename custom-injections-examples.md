DateTime to String

``` ruby
    public class DateToStrInjection : LoopInjection
    {
        protected override bool MatchTypes(Type source, Type target)
        {
            return source == typeof(DateTime) && target == typeof(string);
        }

        protected override void SetValue(object source, object target, PropertyInfo sp, PropertyInfo tp)
        {
            var val = (DateTime)sp.GetValue(source);
            tp.SetValue(target, val.ToShortDateString());
        }
    }
```

handling enums

``` ruby
    public class IntToEnum : PropertyInjection
    {
        protected override void Execute(PropertyInfo sp, object source, object target)
        {
            if (sp.PropertyType == typeof(int) && IsNotIgnored(sp.Name))
            {
                var targetProp = target.GetType().GetProperty(sp.Name);
                if (targetProp != null && targetProp.PropertyType.IsSubclassOf(typeof(Enum)))
                {
                    targetProp.SetValue(target, sp.GetValue(source));
                }
            }
        }
    }

    public class EnumToInt : PropertyInjection
    {
        protected override void Execute(PropertyInfo sp, object source, object target)
        {
            if (sp.PropertyType.IsSubclassOf(typeof(Enum)) && IsNotIgnored(sp.Name))
            {
                var targetProp = target.GetType().GetProperty(sp.Name);
                if (targetProp != null && targetProp.PropertyType == typeof(int))
                {
                    targetProp.SetValue(target, sp.GetValue(source));
                }
            }
        }
    }
```

handling nullables

``` ruby
    public class NullablesToNormal : PropertyInjection
    {
        protected override void Execute(PropertyInfo sp, object source, object target)
        {
            var tp = target.GetType().GetProperty(sp.Name);
            if (tp != null && IsNotIgnored(sp.Name) && Nullable.GetUnderlyingType(sp.PropertyType) == tp.PropertyType)
            {
                var val = sp.GetValue(source);
                if (val != null)
                    tp.SetValue(target, val);
            }
        }
    }

    public class NormalToNullables : PropertyInjection
    {
        protected override void Execute(PropertyInfo sp, object source, object target)
        {
            var tp = target.GetType().GetProperty(sp.Name);
            if (tp != null && IsNotIgnored(sp.Name) && sp.PropertyType == Nullable.GetUnderlyingType(tp.PropertyType))
            {
                var val = sp.GetValue(source);

                //ignore int = 0 and DateTime = to 1/01/0001
                if (sp.PropertyType == typeof(int) && (int)val == default(int) ||
                    sp.PropertyType == typeof(DateTime) && (DateTime)val == default(DateTime))
                {
                    return;
                }

                tp.SetValue(target, val);
            }
        }
    }
```

from `ICollection<Entity> to int[]`, `Entity` can be any `Subclass` of `Entity` ( used in ProDinner )

``` ruby   
    public class EntitiesToInts : LoopInjection
    {
        protected override bool MatchTypes(Type src, Type trg)
        {
            return trg == typeof(int[])
                && src.IsGenericType 
                && src.GetGenericTypeDefinition() == typeof(ICollection<>)
                && src.GetGenericArguments()[0].IsSubclassOf(typeof(Entity));
        }

        protected override void SetValue(object source, object target, PropertyInfo sp, PropertyInfo tp)
        {
            var val = sp.GetValue(source);
            if (val != null)
            {
                tp.SetValue(target, (val as IEnumerable<Entity>).Select(o => o.Id).ToArray());
            }
        }
    }
```

IDataReader to object

``` ruby
    public class ReaderInjection : KnownSourceInjection<IDataReader>
    {
        protected override void Inject(IDataReader source, object target)
        {
            for (var i = 0; i < source.FieldCount; i++)
            {
                var trgProp = target.GetType().GetProperty(source.GetName(i), BindingFlags.IgnoreCase | BindingFlags.Public | BindingFlags.Instance);
                if (trgProp == null) continue;

                var value = source.GetValue(i);
                if (value == DBNull.Value) continue;

                trgProp.SetValue(target, value);
            }
        }
    }
```
string to textbox (windows forms), textbox name is "txt" + PropName
``` ruby
    public class StringToTextBox : KnownTargetInjection<Form>
    {
        protected override void Inject(object source, ref Form form)
        {
            var sourceProps = source.GetType().GetProperties();
            foreach (var sourceProp in sourceProps)
            {
                var textBox = form.Controls["txt" + sourceProp.Name] as TextBox;
                if (textBox == null) continue;

                textBox.Text = (string)sourceProp.GetValue(source);
            }
        }
    }
```

used in testing to check that 2 objects matching properties have the same values

``` ruby
    public class AreEqual : LoopInjection
    {
        protected override void SetValue(object source, object target, PropertyInfo sp, PropertyInfo tp)
        {
            Assert.AreEqual(sp.GetValue(source), tp.GetValue(target));
        }
    }
```