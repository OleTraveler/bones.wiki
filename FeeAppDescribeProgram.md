The question I'm trying to answer: Is using the Free Applicative with GADT (Generalized Abstract Data Types) a nice tool or design overkill.

On the positive side, it seems like defining your application at a high level is nice and readable. But can't I do this without Free Applicative?

```
(httpPostEndpoint[JsonProducer]("/brainTreeCreditCard").lift, validate[JsonProducer, CC](extractData).lift , save(extractData).lift, httpResponse(extractData).lift, httpErrorResponse[ExtractionError]().lift)
      .mapN( { case (extractJson, doValidation, saveData, respond, respondError) =>

        doValidation(extractJson()) match {
          case Valid(valid) => {
            saveData(valid)
            respond(valid)
          }
          case Invalid(error) => {
            respondError(error.head)
          }
        }

      })
```

And at this point, I still haven't figured out why the natural transformation to Doc[_] doesn't error out.  The gist is that each of our Free Applicative type parameters are basically `() => T` for the Post, then `T => Validation[NonEmptyList[ErrorClass]], U` for validation, `U => Unit` for Db (though I it will end up being U => IO) and finally `U => Unit` for the response (though this might also be better using the type  T => IO, not sure yet).

Now the transformation from `ProgramModuleOp[A]` to `Doc[A]` doesn't do anything with the A, it just redefines whatever ProgramModuleOp class is in terms of documentation. The Doc doesn't care about what the A is.  However, the interpreter (or transformation function) has 