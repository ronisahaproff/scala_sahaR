# Scala 3 Pure Functional Programming Lab: Order Checkout Pipeline

A hands-on, **20–25 minute** Scala 3 lab demonstrating core **Pure Functional Programming (FP)** principles using only the Scala standard library—no external dependencies required.

## Learning Objectives

By completing this lab, you will practice:

- **Functional Core, Imperative Shell:** Keeping all business logic 100% pure and isolating side effects (`println`) at the `@main` boundary.
- **Algebraic Data Types (ADTs):** Modeling domain states and failure modes with Scala 3 `enum` and immutable `case class` types.
- **Total Functions (Errors as Values):** Replacing runtime exceptions (`throw`) and `null` with explicit `Either[OrderError, A]` return types.
- **Immutable Aggregations:** Using `foldLeft` instead of mutable `var` accumulators or loops.
- **Railway-Oriented Composition:** Chaining dependent fallible steps cleanly with `for`-comprehensions.

---

## Prerequisites & Setup

Choose either option to run the lab:

### Option 1: Local with `scala-cli` (Recommended)
1. Save the starter code below as `PureCheckoutLab.scala`.
2. Run it directly from your terminal:
   ```bash
   scala-cli run PureCheckoutLab.scala
   ```

### Option 2: Browser with Scastie
1. Open [Scastie](https://scastie.scala-lang.org/).
2. Ensure **Scala 3** is selected under **Build Settings**.
3. Paste the starter code and click **Run**.

---

## Starter Code (`PureCheckoutLab.scala`)

Copy this code into `PureCheckoutLab.scala` and implement the four methods marked `???`.

```scala
// 1. Domain Modeling with Immutable ADTs
enum OrderError:
  case EmptyCart
  case OutOfStock(itemName: String)
  case InvalidCoupon(code: String)
  case InsufficientFunds(required: Double, available: Double)

case class Item(name: String, price: Double, inStock: Boolean)
case class Cart(items: List[Item], couponCode: Option[String])
case class Receipt(
  items: List[Item],
  subtotal: Double,
  discount: Double,
  finalTotal: Double,
  remainingBalance: Double
)

object PureCheckoutLab:

  // Pure lookup data (simulating configuration without external I/O)
  val validCoupons: Map[String, Double] = Map(
    "SCALA10" -> 0.10,
    "FP20"    -> 0.20
  )

  // Step 1: Ensure cart is non-empty AND all items are in stock.
  // - Return Left(OrderError.EmptyCart) if cart.items is empty.
  // - Return Left(OrderError.OutOfStock(item.name)) for the first out-of-stock item.
  // - Otherwise return Right(cart.items).
  def validateCart(cart: Cart): Either[OrderError, List[Item]] =
    ???

  // Step 2: Calculate subtotal using a pure fold (avoid var / loops).
  def calculateSubtotal(items: List[Item]): Double =
    ???

  // Step 3: Resolve discount percentage from an optional coupon code.
  // - None -> Right(0.0)
  // - Some(code) found in validCoupons -> Right(rate)
  // - Some(code) not found -> Left(OrderError.InvalidCoupon(code))
  def resolveDiscountRate(coupon: Option[String]): Either[OrderError, Double] =
    ???

  // Step 4: Compose Steps 1–3 with balance verification using a for-comprehension.
  // Deduct finalTotal from walletBalance and return Right(Receipt(...)),
  // or Left(OrderError.InsufficientFunds(finalTotal, walletBalance)).
  def checkout(cart: Cart, walletBalance: Double): Either[OrderError, Receipt] =
    ???

  // Impure shell at the edge of the program
  @main def runPureLab(): Unit =
    val laptop = Item("Laptop", 1000.0, inStock = true)
    val mouse  = Item("Mouse", 50.0, inStock = true)
    val cable  = Item("USB-C Cable", 20.0, inStock = false)

    val scenarios = List(
      "Valid Order"        -> checkout(Cart(List(laptop, mouse), Some("SCALA10")), 1200.0),
      "Empty Cart"         -> checkout(Cart(Nil, None), 500.0),
      "Out of Stock"       -> checkout(Cart(List(laptop, cable), None), 1500.0),
      "Invalid Coupon"     -> checkout(Cart(List(mouse), Some("FAKE50")), 100.0),
      "Insufficient Funds" -> checkout(Cart(List(laptop), Some("FP20")), 500.0)
    )

    scenarios.foreach { (label, result) =>
      println(f"$label%-20s => $result")
    }
```

---

## Step-by-Step Instructions & Hints

> **Pure FP Ground Rules:** Do **not** use `var`, `return`, `throw`, `null`, or `println` inside `validateCart`, `calculateSubtotal`, `resolveDiscountRate`, or `checkout`.

1. **Step 1 — `validateCart(cart)`**
   - Check `cart.items.isEmpty` first.
   - Use `cart.items.find(!_.inStock)` to locate the first unavailable item and pattern match on the resulting `Option[Item]`.
2. **Step 2 — `calculateSubtotal(items)`**
   - Use `items.foldLeft(0.0)((acc, item) => acc + item.price)` to sum prices without mutating state.
3. **Step 3 — `resolveDiscountRate(coupon)`**
   - Pattern match on `coupon` (`None` vs. `Some(code)`).
   - Tip: `validCoupons.get(code).toRight(OrderError.InvalidCoupon(code))` converts an `Option[Double]` directly into `Either[OrderError, Double]`.
4. **Step 4 — `checkout(cart, walletBalance)`**
   - Chain `validateCart`, `resolveDiscountRate`, and a balance check inside a single `for`-comprehension.
   - Tip: Use `Either.cond(walletBalance >= finalTotal, walletBalance - finalTotal, OrderError.InsufficientFunds(finalTotal, walletBalance))` for the final step.

---

## Expected Output

When all four steps are implemented properly, running the program prints:

```text
Valid Order          => Right(Receipt(List(Item(Laptop,1000.0,true), Item(Mouse,50.0,true)),1050.0,105.0,945.0,255.0))
Empty Cart           => Left(EmptyCart)
Out of Stock         => Left(OutOfStock(USB-C Cable))
Invalid Coupon       => Left(InvalidCoupon(FAKE50))
Insufficient Funds   => Left(InsufficientFunds(800.0,500.0))
```

---

## Stretch Challenge (Early Finishers)

Notice how `validateCart` stops at the **first** out-of-stock item because `Either` short-circuits on the first `Left`.

1. Add a new case `MultipleOutOfStock(itemNames: List[String])` to `OrderError`.
2. Write `validateCartAll(cart: Cart): Either[OrderError, List[Item]]` that collects **all** out-of-stock item names in a single pass using `filterNot(_.inStock)` before deciding whether to return `Left` or `Right`.

---

<details>
<summary><strong>Click to reveal Reference Solution</strong></summary>

```scala
  def validateCart(cart: Cart): Either[OrderError, List[Item]] =
    if cart.items.isEmpty then
      Left(OrderError.EmptyCart)
    else
      cart.items.find(!_.inStock) match
        case Some(missingItem) => Left(OrderError.OutOfStock(missingItem.name))
        case None              => Right(cart.items)

  def calculateSubtotal(items: List[Item]): Double =
    items.foldLeft(0.0)((acc, item) => acc + item.price)

  def resolveDiscountRate(coupon: Option[String]): Either[OrderError, Double] =
    coupon match
      case None => Right(0.0)
      case Some(code) =>
        validCoupons.get(code).toRight(OrderError.InvalidCoupon(code))

  def checkout(cart: Cart, walletBalance: Double): Either[OrderError, Receipt] =
    for
      validItems   <- validateCart(cart)
      discountRate <- resolveDiscountRate(cart.couponCode)
      subtotal      = calculateSubtotal(validItems)
      discount      = subtotal * discountRate
      finalTotal    = subtotal - discount
      remaining    <- Either.cond(
                        walletBalance >= finalTotal,
                        right = walletBalance - finalTotal,
                        left  = OrderError.InsufficientFunds(finalTotal, walletBalance)
                      )
    yield Receipt(validItems, subtotal, discount, finalTotal, remaining)
```

</details>