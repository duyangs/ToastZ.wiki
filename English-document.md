**Welcome to the ToastZ wiki!**

>ToastZ is a customizable Toast. It is quite individual, concise and powerful. Please read the document and source code for details.

## Integrated approach：
- **Gradle**

*Step1.Add it in your root build.gradle at the end of repositories:*

```groovy
	allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}
```

*Step2.Add the dependency:*

```groovy
	dependencies {
	        implementation 'com.github.duyangs:ToastZ:0.0.1'
	}
```

- **Maven**

*Step 1. Add the JitPack repository to your build file*

```groovy
	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>
```

*Step 2. Add the dependency*

```groovy
	<dependency>
	    <groupId>com.github.duyangs</groupId>
	    <artifactId>ToastZ</artifactId>
	    <version>0.0.1</version>
	</dependency>
```

## Configuration method：
- Conventional mode

```java
ToastZLib.init(this)//初始化，Context
```
- Advanced mode

```java
//step1
ToastZLib.init(this)//init，Context

//step2
ToastZ.with().setGravity(Gravity.TOP)//Set the Toast display position， Gravity.CENTER、Gravity.TOP or Gravity.BOTTOM.
                .setSuccessColor(Color.parseColor("#909090"))//Set“Success”mode the Toast background color,@ColorInt
                .setInfoColor(Color.parseColor("#909090"))//Set“Info”mode the Toast background color,@ColorInt
                .setWarningColor(Color.parseColor("#909090"))//Set“Warning”mode the Toast background color,@ColorInt
                .setErrorColor(Color.parseColor("#909090"))//Set“Error”mode the Toast background color,@ColorInt
                .setTextSize(16)//Set the Toast text size，unit:sp
                .setTextColor(Color.parseColor("#FFFFFF"))//Set Toast text color，@ColorInt
                .setToastTypeface(Typeface.create("sans-serif-condensed", Typeface.NORMAL))//Set Toast font，Typeface
                .tintIcon(true)//Set whether Toast Icon is displayed，true or false
                .apply()

//reset
ToastZ.with().reset()
```

## How to use：
- Conventional mode

```java
ToastZ.normal("normal")//Only show text，normal mode
ToastZ.success(R.string.success)//success mode
ToastZ.warning("warning")//warning mode
ToastZ.error("error")//error mode

ToastZ.cancelToast()//Manually canceling the Toast
```
- Advanced mode

```java
//normal
ToastZ.normal(@NonNull msg: Any)

ToastZ.normal(@NonNull msg: Any, gravity: Int)

ToastZ.normal(@NonNull msg: Any, gravity: Int, duration: Int)

ToastZ.normal(@NonNull msg: Any, gravity: Int, duration: Int, icon: Drawable?)

    /**
     * @param msg Any Need to show information，only StringRes or String.
     * @param gravity Toast display position, Gravity.CENTER、Gravity.TOP or Gravity.BOTTOM.
     * @param duration Toast display time, Toast.LENGTH_SHORT or Toast.LENGTH_LONG.
     * @param icon Icon of Toast, only Drawable
     * @param withIcon Whether to show Toast icon,true or false.
     */
ToastZ.normal(@NonNull msg: Any, gravity: Int, duration: Int, icon: Drawable?, withIcon: Boolean)

//success
ToastZ.success(@NonNull msg: Any)

ToastZ.success(@NonNull msg: Any, gravity: Int)

ToastZ.success(@NonNull msg: Any, gravity: Int, duration: Int)

    /**
     * @param msg Any Need to show information，only StringRes or String.
     * @param gravity Toast display position, Gravity.CENTER、Gravity.TOP or Gravity.BOTTOM.
     * @param duration Toast display time, Toast.LENGTH_SHORT or Toast.LENGTH_LONG.
     * @param withIcon Whether to show Toast icon,true or false.
     */
ToastZ.success(@NonNull msg: Any, gravity: Int, duration: Int, withIcon: Boolean)

//info
ToastZ.info(@NonNull msg: Any)

ToastZ.info(@NonNull msg: Any, gravity: Int)

ToastZ.info(@NonNull msg: Any, gravity: Int, duration: Int)

    /**
     * @param msg Any Need to show information，only StringRes or String.
     * @param gravity Toast display position, Gravity.CENTER、Gravity.TOP or Gravity.BOTTOM.
     * @param duration Toast display time, Toast.LENGTH_SHORT or Toast.LENGTH_LONG.
     * @param withIcon Whether to show Toast icon,true or false.
     */
ToastZ.info(@NonNull msg: Any, gravity: Int, duration: Int, withIcon: Boolean)

//warning
ToastZ.warning(@NonNull msg: Any)

ToastZ.warning(@NonNull msg: Any, gravity: Int)

ToastZ.warning(@NonNull msg: Any, gravity: Int, duration: Int)

    /**
     * @param msg Any Need to show information，only StringRes or String.
     * @param gravity Toast display position, Gravity.CENTER、Gravity.TOP or Gravity.BOTTOM.
     * @param duration Toast display time, Toast.LENGTH_SHORT or Toast.LENGTH_LONG.
     * @param withIcon Whether to show Toast icon,true or false.
     */
ToastZ.warning(@NonNull msg: Any, gravity: Int, duration: Int, withIcon: Boolean)

//error
ToastZ.error(@NonNull msg: Any)

ToastZ.error(@NonNull msg: Any, gravity: Int)

ToastZ.error(@NonNull msg: Any, gravity: Int, duration: Int)

    /**
     * @param msg Any Need to show information，only StringRes or String.
     * @param gravity Toast display position, Gravity.CENTER、Gravity.TOP or Gravity.BOTTOM.
     * @param duration Toast display time, Toast.LENGTH_SHORT or Toast.LENGTH_LONG.
     * @param withIcon Whether to show Toast icon,true or false.
     */
ToastZ.error(@NonNull msg: Any, gravity: Int, duration: Int, withIcon: Boolean)

//custom
ToastZ.custom(@NonNull msg: Any, @DrawableRes icon: Drawable, @ColorInt tintColor: Int, duration: Int)

ToastZ.custom(@NonNull msg: Any, gravity: Int, @DrawableRes icon: Drawable, @ColorInt tintColor: Int, duration: Int)

ToastZ.custom(@NonNull msg: Any, gravity: Int, @DrawableRes icon: Drawable, @ColorInt tintColor: Int, duration: Int, withIcon: Boolean)

    /**
     * @param msg Any Need to show information，only StringRes or String.
     * @param gravity Toast display position, Gravity.CENTER、Gravity.TOP or Gravity.BOTTOM.
     * @param iconRes Toast icon，only DrawableRes.
     * @param tintColor Toast background color, only ColorInt.
     * @param duration Toast display time, Toast.LENGTH_SHORT or Toast.LENGTH_LONG.
     * @param withIcon Whether to show Toast icon,true or false.
     * @param shouldTint Whether to modify the Toast background,true or false.
     */
ToastZ.custom(@NonNull msg: Any, gravity: Int, @DrawableRes iconRes: Int, @ColorInt tintColor: Int, duration: Int,
               withIcon: Boolean, shouldTint: Boolean)
```

**More content can be viewed from the source code**
