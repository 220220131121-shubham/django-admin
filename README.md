# Django Admin – Detailed Revision Notes (Hinglish)
Focus: **concept clarity + syntax + usage + constraints**

Covered Topics:

1. Registering Models
2. ModelAdmin
3. list_display
4. search_fields
5. list_filter
6. ordering
7. readonly_fields
8. Inline Models (TabularInline & StackedInline)

---

# 1️⃣ Registering Models

## Concept

Django Admin **automatic admin dashboard** provide karta hai jisse database records manage kar sakte hain.

Lekin **model admin me tab tak visible nahi hota jab tak usko register na karein**.

---

## Syntax

`admin.py`

```python
from django.contrib import admin
from .models import Product

admin.site.register(Product)
```

---

## Workflow

```
Model (models.py)
        ↓
Register (admin.py)
        ↓
Admin Panel
        ↓
Create / Edit / Delete Records
```

---

## Example Model

```python
from django.db import models

class Product(models.Model):
    name = models.CharField(max_length=100)
    price = models.IntegerField()

    def __str__(self):
        return self.name
```

Admin me automatically **form generate ho jata hai**.

---

## Key Points

Fact:

* register kiye bina model admin me **show nahi hota**
* Django **automatic CRUD interface** generate karta hai

---

# 2️⃣ ModelAdmin

## Concept

`ModelAdmin` ek **configuration class** hai jo admin interface ka behavior control karti hai.

Isse aap control kar sakte ho:

* columns
* filters
* search
* ordering
* readonly fields

---

## Syntax

```python
from django.contrib import admin
from .models import Product

class ProductAdmin(admin.ModelAdmin):
    pass

admin.site.register(Product, ProductAdmin)
```

---

## Alternative Syntax

```python
@admin.register(Product)
class ProductAdmin(admin.ModelAdmin):
    pass
```

Same behavior.

---

## Admin Architecture

```
Model
   ↓
ModelAdmin
   ↓
Admin UI
```

---

# 3️⃣ list_display

## Concept

Admin list page me **kaunse columns show honge** ye control karta hai.

Default behavior:

```
Product object (1)
Product object (2)
```

Useful nahi hota.

---

## Syntax

```python
class ProductAdmin(admin.ModelAdmin):
    list_display = ["name", "price", "stock"]
```

---

## Result

```
Name       Price      Stock
----------------------------
Laptop     50000      10
Mouse      800        50
```

---

## Allowed Values

`list_display` me use ho sakta hai:

1️⃣ Model fields
2️⃣ Model methods
3️⃣ Admin methods

---

## Example (Custom Column)

```python
class Product(models.Model):
    name = models.CharField(max_length=100)
    stock = models.IntegerField()

    def stock_status(self):
        if self.stock > 0:
            return "Available"
        return "Out of Stock"
```

Admin:

```python
list_display = ["name", "stock_status"]
```

---

## Best Practice

```
5–8 columns max
```

Too many columns → UI clutter.

---

# 4️⃣ search_fields

## Concept

Admin me **search bar enable karta hai**.

Useful when **large dataset** ho.

---

## Syntax

```python
class ProductAdmin(admin.ModelAdmin):
    search_fields = ["name"]
```

Admin me search box appear hota hai.

---

## Query Behavior

Search internally:

```
WHERE name LIKE %query%
```

Example:

```
Search: lap
```

Result:

```
Laptop
Gaming Laptop
Laptop Stand
```

---

## Multiple Fields

```python
search_fields = ["name", "category"]
```

Query:

```
name LIKE %query%
OR category LIKE %query%
```

---

## Searching Related Models

ForeignKey example:

```python
search_fields = ["name", "category__name"]
```

Syntax rule:

```
related_model__field
```

---

## Performance Note

Avoid:

```
large text fields
```

Better:

```
short indexed fields
```

Example:

```
name
sku
email
```

---

# 5️⃣ list_filter

## Concept

Admin sidebar me **filters add karta hai**.

Useful for **dataset browsing**.

---

## Syntax

```python
class ProductAdmin(admin.ModelAdmin):
    list_filter = ["category"]
```

---

## Admin Sidebar

```
Filter
------
Category
• Electronics
• Clothing
• Accessories
```

---

## Multiple Filters

```python
list_filter = ["category", "stock", "created_at"]
```

---

## Date Filter Example

```python
created_at = models.DateTimeField(auto_now_add=True)
```

Admin:

```
Today
Past 7 days
This month
This year
```

Automatically generated.

---

## Best Fields for Filtering

Recommended:

```
BooleanField
ChoiceField
ForeignKey
DateField
```

Avoid:

```
high cardinality text fields
```

---

# 6️⃣ ordering

## Concept

Admin list page ka **default sorting order** control karta hai.

Default:

```
ORDER BY id ASC
```

---

## Syntax

```python
ordering = ["name"]
```

Alphabetical order.

---

## Descending Order

```python
ordering = ["-price"]
```

Rule:

```
-  → descending
no sign → ascending
```

---

## Multiple Sorting

```python
ordering = ["category", "price"]
```

Sorting logic:

1. category
2. price

---

## Example

```
Accessories   800
Accessories   1500
Electronics   30000
Electronics   50000
```

---

## Important Note

User admin UI me **column header click karke sorting change kar sakta hai**.

`ordering` sirf **default order** set karta hai.

---

# 7️⃣ readonly_fields

## Concept

Fields ko **editable nahi but visible** banata hai.

---

## Syntax

```python
class ProductAdmin(admin.ModelAdmin):
    readonly_fields = ["created_at"]
```

---

## Example

Admin form:

```
Name        → editable
Price       → editable
Created At  → read only
```

---

## Multiple Fields

```python
readonly_fields = ["id", "created_at"]
```

---

## Important Constraint

`readonly_fields` **admin level restriction hai**.

Code se change possible:

```python
product.created_at = new_value
product.save()
```

---

## Calculated Field Example

```python
def inventory_value(self):
    return self.price * self.stock
```

Admin:

```
readonly_fields = ["inventory_value"]
```

Admin page me **calculated value show hoti hai**.

---

# 8️⃣ Inline Models

## Concept

Related models ko **same admin page me edit karne** ke liye use hote hain.

Requirement:

```
ForeignKey relation required
```

---

## Example Relationship

```
Order
   │
   ├── OrderItem
   ├── OrderItem
   └── OrderItem
```

---

# TabularInline

Table layout.

```python
class OrderItemInline(admin.TabularInline):
    model = OrderItem
```

Admin layout:

```
Product       Quantity
-----------------------
Laptop        1
Mouse         2
Keyboard      1
```

Best for:

```
many records
simple fields
```

---

# StackedInline

Block layout.

```python
class OrderItemInline(admin.StackedInline):
    model = OrderItem
```

Layout:

```
Product: Laptop
Quantity: 1

Product: Mouse
Quantity: 2
```

Best for:

```
complex forms
few records
```

---

# Inline Configuration

### Extra Rows

```python
extra = 2
```

Admin me 2 empty rows.

---

### Limit Records

```python
max_num = 5
```

Maximum 5 inline items allowed.

---

# Comparison

| Feature    | TabularInline | StackedInline |
| ---------- | ------------- | ------------- |
| Layout     | Table         | Block         |
| Space      | Compact       | Large         |
| Records    | Many          | Few           |
| Complexity | Simple        | Complex       |

---

# Admin Configuration Example (Real Project)

```python
class ProductAdmin(admin.ModelAdmin):

    list_display = ["name", "price", "stock", "created_at"]

    search_fields = ["name", "brand"]

    list_filter = ["category", "created_at"]

    ordering = ["-created_at"]

    readonly_fields = ["created_at", "updated_at"]
```

---

# Core Django Admin Features Summary

```
register()        → model admin me visible
ModelAdmin        → admin behavior control
list_display      → table columns
search_fields     → search bar
list_filter       → sidebar filters
ordering          → default sorting
readonly_fields   → non editable fields
inlines           → related objects same page me
```
