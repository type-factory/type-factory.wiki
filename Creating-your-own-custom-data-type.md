# Overview

We will demonstrate how easy it is to create a custom data type using a currency code 
([ISO 4217](https://en.wikipedia.org/wiki/ISO_4217)) data type as an example. 

Our `CurrencyCode` data type will ensure data quality with built-in validation and clean-up. It will be an immutable data type implementing `CharSequence` and supporting `equals()`, `hashCode()` and `toString()` methods. It will be created with minimal effort.

# Using a custom data type

By defining custom data type we can simplify our data models to the following. Notice that we don't need to use regex pattern validation constraints, nor do we need to use clean-up code – for example trimming whitespace and uppercasing the currency code.

```java
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import java.math.BigDecimal;
import lombok.Data;

@Data
public class CurrencyAmount {

  @NotBlank
  private CurrencyCode currencyCode; // Our custom data type for currency codes.

  @NotNull
  private BigDecimal amount;
}
```

In the above code we specify the `@NotBlank` constraint to signify the `currencyCode` as a mandatory property. If it were optional we would omit this constraint.

# Creating a custom data type

So how does this work and what does the `CurrencyCode` class look like? 

## Step 1 – Create a TypeParser

Type Factory's `TypeParser` lies at the heart of our custom data types. `TypeParser` instances are immutable and thread-safe – they can be shared across multiple threads. It is recommended to create them once and reuse them.

Create `TypeParser` instances using a builder to configure what characters are acceptable, the min and max size restrictions, and what transformations should be applied to the data. 

A `TypeParser` example for a currency code is shown below:

```java
static final TypeParser TYPE_PARSER = TypeParser.builder() // ①
    .acceptCharRange('a', 'z') // ②
    .acceptCharRange('A', 'Z')
    .fixedSize(3)              // ③
    .removeAllWhitespace()     // ④
    .toUpperCase()             // ⑤
    .build();
```

① We create a static, immutable, thread-safe, type-parser using a builder.
This type-parser will do the heavy lifting of parsing, validating and cleaning an
input value so that a valid `CurrencyCode` can be created.

② We specify the characters that are acceptable for a currency code.

③ We specify that the parsed value for a currency code must be exactly 3
characters. For other types you can specify min and max sizes.

④ We will _remove_ any whitespace that is present in incoming values while parsing
it. For other types, you could also choose to _forbid_, _normalise_, _preserve_, 
or _convert_ whitespace characters to some other character.

⑤ The parser will convert any lowercase letters to uppercase.

### Why the built-in cleanup? 

Why remove whitespace and uppercase the parsed value? We are firm believers in the [robustness principle](https://en.wikipedia.org/wiki/Robustness_principle), also known as Postel's Law, which can be paraphrased as "be conservative or strict in what you send and liberal or forgiving in what you accept".


## Step 2 – Create our CurrencyCode custom type

Now we will create a `CurrencyCode` data type that uses our `TypeParser` instance. It will be a plain-old-Java-object (POJO) that extends the `StringType` class from the Type Factory library. Java `record` types are also supported. In the future we will also support [Java "value" types](https://openjdk.org/projects/valhalla/) when they become available.

```java
import org.typefactory.StringType;
import org.typefactory.TypeParser;

public final class CurrencyCode extends StringType {                 // ①

  public static final MessageCode ERROR_MESSAGE = MessageCode.of(    // ②
      "invalid.currency.code", 
      "must be a 3 alpha character currency code");

  private static final TypeParser TYPE_PARSER = TypeParser.builder()
      .messageCode(ERROR_MESSAGE) // ②
      .acceptCharRange('a', 'z')
      .acceptCharRange('A', 'Z')
      .fixedSize(3)
      .removeAllWhitespace()
      .convertEmptyToNull()       // ③
      .toUpperCase()
      .build();

  private CurrencyCode(final String value) {  // ④
    super(value);
  }

  /**
   * Creates a currency code instance from the provided value. The value
   * will be trimmed of whitespace and be uppercased.
   * 
   * @param value a 3 character currency code - whitespace will be ignored and the value will be uppercased
   * @return a currency code instance or null if the provided value was null, empty or blank.
   * @throws InvalidValueException if the provided value is not a 3 alpha character currency code.
   */
  public static CurrencyCode of(final CharSequence value) {  // ⑤
    return TYPE_PARSER.parseToStringType(value, CurrencyCode::new); 
  }
}
```

① Our currency code class is declared to be “final” and it will also be immutable.
By extending `StringType` it will also implement `CharSequence`, `Comparable`
and `Serializable`, and receive default implementations of all their required
methods, as well as receive appropriate implementations of the `equals`,
`hashCode` and `toString` methods.

② We provide a message code with a default error message. This message code will be used to
construct `InvalidValueException` for invalid values. Error messages can be localized
by providing localized property file resource bundles.

③ We would like our type-parser to convert empty values to null. This means that 
the type parser will return `null` if provided an input value that is null, empty or blank 
(contains only whitespace). If you prefer, you could also choose to configure the type-parser to
`preserveNullAndEmpty()` or `convertNullToEmpty()`.

④ We provide a _private_ constructor because we'd like all
instantiation to occur via the factory method defined in step ⑤. You can,
of course, choose to use a constructor instead a factory method.

⑤ We provide a static factory method, `of(value)`, to instantiate
a `CurrencyCode`. Because we have configured the type-parser
to remove all whitespace and to convert empty string to null, the `of(value)` method
will return null if the provided `value` is null, empty or blank (contains only whitespace).

# Test once, use everywhere

Write tests for your custom data type just once, then use it across all your applications and services – confident that it will work correctly and predictably everywhere.

Example of unit tests for the `CurrencyCode` class are shown below.

```java
import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatObject;
import static org.assertj.core.api.AssertionsForClassTypes.assertThatThrownBy;

import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;
import org.junit.jupiter.params.provider.EmptySource;
import org.junit.jupiter.params.provider.NullSource;
import org.junit.jupiter.params.provider.ValueSource;
import org.typefactory.InvalidValueException;

class CurrencyCodeTest {

  @ParameterizedTest
  @NullSource
  @EmptySource
  @ValueSource(strings = {" ", "   ", "\t\t", "\n\n", "\n\r", "\t\n\r"})
  void of_shouldReturnNull_forNullEmptyAndBlankValues(final String value) {
    final CurrencyCode actual = CurrencyCode.of(value);
    assertThat((CharSequence) actual).isNull();
  }

  @ParameterizedTest
  @CsvSource(textBlock = """
      VALUE     | EXPECTED-value() | EXPECTED-toString()
      AUD       | AUD              | AUD
      ' aud '   | AUD              | AUD
      '\tAUD\t' | AUD              | AUD
      uSd       | USD              | USD
      Nzd       | NZD              | NZD
      eur       | EUR              | EUR
      """,
      delimiter = '|', useHeadersInDisplayName = true)
  void of_shouldCreateCurrencyCodeInstanceAsExpected(
      final String value, final String expectedValue, final String expectedToString) {

    final CurrencyCode actual = CurrencyCode.of(value);

    assertThat(actual.value()).isEqualTo(expectedValue);
    assertThatObject(actual).hasToString(expectedToString);
  }

  @ParameterizedTest
  @CsvSource(textBlock = """
      AU   | Invalid value - too short, minimum length is 3.
      AUSD | Invalid value - too long, maximum length is 3.
      USAD | Invalid value - too long, maximum length is 3.
      61D  | Invalid value - invalid character 6 U+0036 DIGIT SIX.
      """, delimiter = '|')
  void of_shouldThrowExceptionForInvalidValues(
      final String value, final String expectedExceptionMessage) {
    
    assertThatThrownBy(() -> CurrencyCode.of(value))
        .isInstanceOf(InvalidValueException.class)
        .hasMessage(CurrencyCode.ERROR_MESSAGE.message() + ". " + expectedExceptionMessage)
        .hasFieldOrPropertyWithValue("parserErrorMessage", expectedExceptionMessage)
        .hasFieldOrPropertyWithValue("messageCode", CurrencyCode.ERROR_MESSAGE.code());
  }
}
```

# A note about valid values versus null or empty values

The Type Factory `TypeParser` does not consider null or empty values to be invalid. It will only throw an `InvalidValueException` if the value is non-null/non-empty and does not meet the criteria specified in the builder.

You should add `@NotNull`, `@NotEmpty` or `@NotBlank` constraints to any _mandatory_ custom data type properties or arguments. _Optional_ properties need no such constraint.

Consider the following class:

```java
@Data
class SomeAPIRequestModel {

  @NotBlank
  private CurrencyCode preferredCurrency; // Mandatory property

  private CurrencyCode alternateCurrency; // Optional property
}
```

If our `CurrencyCode` threw an exception when parsing empty strings then a request would fail if the `alternateCurrency` was provided as `""`. Remember, while our type parser requires a fixed size of 3 characters, we also configured it to remove all whitespace and convert empty string to null. 

# Conclusion

We have demonstrated how easy it is to create a custom data type using a currency code as an example. 

Our custom data type ensures data quality with built-in validation and clean-up. Our custom data type implements `CharSequence` for maximum portability and also provides `equals()`, `hashCode()` and `toString()` methods with no extra effort.

An example of the currency code custom data type and associated unit tests are provided in GitHub:

- [CurrencyCode.java](https://github.com/type-factory/type-factory/blob/main/type-factory-examples/src/main/java/org/typefactory/stringtypes/CountryCode.java)
- [CurrencyCodeTest.java](https://github.com/type-factory/type-factory/blob/main/type-factory-examples/src/test/java/org/typefactory/stringtypes/CurrencyCodeTest.java)

