Welcome to the android-utils wiki!

* To check internet connection.

* Validation for empty EditText boxes.

* Validation for mobile number.

* Validate EditText values against user defined patterns (e.g mobile number patterns).

* Validate length of EditText values.

* Validation for special characters in EditText values.

* To show Toast messages.

## **How To Add** 

`compile 'com.calibraint.android:android-utils:1.0.0'`

_Add `mavenLocal() `inside allprojects..._

`allprojects {`
    `repositories {`
        `jcenter()`
        `mavenLocal()`

    `}`
`}`

## **How To Use**

**### To check internet connection**

`AndroidUtils.isInternetAvailable(context);`

_Show Custom Toast message to user if internet is not available:_

`AndroidUtils.isInternetAvailable(Context context, String msg);`

**### To check empty EditText**

_To check single EditText:_

`AndroidUtils.nonEmpty(EditText editText)`

_To check single EditText and so validation message if EditText is empty:_

`AndroidUtils.nonEmpty(Context context, EditText editText, String msg)`

**### To check multiple EditText**

`AndroidUtils.checkAllEditTexts(EditText text1, EditText text2,... EditText text_n);`

_Check multiple EditText and show validation message if any one of them is empty:_

`AndroidUtils.checkAllEditTexts(Context context, String msg, EditText text1, EditText text2,... EditText text_n);`

**### To Show Toast**

`AndroidUtils.showToast(Context context, String msg);`

**### Email Validation**

`AndroidUtils.validateEmail(EditText editText);`

_To show validation message if email is not valid:_

`AndroidUtils.validateEmail(Context context, EditText editText, String msg);`

**### To check EditText Minimum Length ***

`AndroidUtils.matchMinLength(EditText editText, int length);`

_To show validation message if minimum length is not matched:_

`AndroidUtils.matchMinLength(Context context, EditText editText, int length, String msg);`

**### To Check input length of EditText is matched or not**

`AndroidUtils.matchLength(EditText editText, int length);`

_To show validation message if minimum length is not matched:_

`AndroidUtils.matchLength(Context context, EditText editText, int length, String msg);`

**### To check Two or more EditText values are identical against an EditText**

`AndroidUtils.matchText(EditText targetEditText, EditText text1, EditText2);

_To show validation message if any of EditText is not matched against mentioned EditText value:_

`AndroidUtils.matchText(Context context, String msg, EditText targetEditText, EditText text1, EditText2);

**### To check special character is there or not**

`AndroidUtils.noSpecialCharacters(EditText editText);`

_To show validation message if special characters are there:_

`AndroidUtils.noSpecialCharacters(Context context, EditText editText, String msg);`

**### To validate mobile number**

`AndroidUtils.mobileNumberValidation(EditText editText);`

_To show validation message if mobile number validation fails:_

`AndroidUtils.mobileNumberValidation(Context context, EditText editText, String msgToShow);`

**### To validate mobile number against particular pattern**

Example patter:

`AndroidUtils.mobileNumberValidation(EditText editText, Pattern pattern);`

_To show validation message if mobile number validation fails:_

`AndroidUtils.mobileNumberValidation(Context context, EditText editText, Pattern pattern, String msg);`

**###To validate mobile number with minimum and maximum length**

`AndroidUtils.mobileNumberValidation(EditText editText, int minimum, int maximum)`;

_To show validation message if mobile number validation fails:_

`AndroidUtils.mobileNumberValidation(Context context, EditText editText, int minimum, int maximum, String msg)`;












