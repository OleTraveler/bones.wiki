# Inspiration

I'm not a particular big supporter of JavaScript, but I have been forced to use it.  One of the bright spots was running across the [Joi](https://github.com/hapijs/joi) validation library.  Joi uses [declarative programming](https://stackoverflow.com/questions/129628/what-is-declarative-programming) to build an internal data structure which contains schema validation information.  Joi is then passed a JSON object (or whatever it is in JavaScript) and returns error information.

# From The Ashes of Scalaz Validation
Now, I've been using Scalaz validation for sometime and it's great.  However, it has been quite verbose and repetitive for me.  I have tried to build libraries around Scalaz validation to make the syntax a bit cleaner.  For instance, I help Lars with [Scalaz Validation Extensions](https://github.com/typelevel/scalaz-contrib/tree/master/validation-ext) which is a declarative syntax around Scalaz validation and also built my own [failed attempt](https://github.com/OleTraveler/czar-of-convert) of a library where the premise was to use Kleisli Arrows to compose `type Validator[+E, T] = T => E\/T` functions.

# Free Ap!
Recently, I have been introduced to Free Applicative watching the John de Goes [Free Applicative](https://www.youtube.com/watch?v=H28QqxO7Ihc) video.  The Bones Validation project is attempt to create Joi like syntax using Cat's Free Applicative.  The advantage of using Free Applicative is that we can develop different types of interpreters.  The most obvious interpreter would be marshalling and unmarshalling from JSON to case class and vice versa.  However, some other interesting interpreters would be a documentation interpreter to turn the internal schema into swagger or even auto generate some html and JavaScript to post data to an endpoint using the data descriptions.

# Xenomorph
About half way through coding the prototype, I found watch the [Xenomorph Video](https://www.youtube.com/watch?v=oRLkb6mqvVM) which is basically trying to solve the exact same problem.  I decided to finish this project because I figured it would be a good exercise and also I think that Joi syntax looks a little nicer than Xenomorph syntax.  Also, inner workings of Xenomorph has some very challenging concept that I haven't quite grasped yet -- though it does use Free Applicative as well.  At some point it would be great to reflect the differences between these two projects.

# Examples
Here's a [link](https://github.com/OleTraveler/bones/blob/master/src/test/scala/com/ot/bones/ValidationTest.scala) to the working prototype and I must say that I think the syntax and how it works it pretty nifty.  Here is an example syntax to validate a credit card object.

```scala
    val prog = obj.obj12 (
      key("firstFive").string().matchesRegex("[0-9]{5}".r),
      key("lastFour").string().matchesRegex("[0-9]{4}".r),
      key("uuid").string().asUuid(),
      key("token").string().asUuid(),
      key("ccType").string().custom("to CreditCardType", toCreditCardType),
      key("expMonth").int().between(1,12),
      key("expYear").int().between(1950,9999),
      key("cardHolder").string(),
      key("currencyIso").string().length(3),
      key("deletedAt").string().optional().asIsoDateTime(),
      key("lastModifiedRequest").string().asUuid(),
      key("billingLocation").obj2(
        key("countryIso").string().valid(isoList:_*),
        key("zipCode").string().optional()
      ).optional().transform[BillingLocation]
    ).transform[CC]
    //final type is basically BonesOp[CC] which we can lift to a FreeApplicative and run natural transformations.
```

# Current Deficiencies
* That obj12 method is pretty ugly.  
* Validating two fields together is currently not possible (eg is expMonth / expYear > today).  
* Only unmarshalling (JSON to Case Class) is supported.