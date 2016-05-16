Some questions from Sahar:
These questions relate to our class. 

1. When we started Row, how it has been handled in the code (LunchList)?

2. In the old Restaurant, how was it connected to the class Restaurant?

3. In the storedetail (now talking about Discount), when we set some class variables, those variables are going to be for the main layout or for the category layout?

----
Answers.

1. Row is a layout concept, it's going to be instantiated as a visual item in the list. In order for this, we need to use the inflater class in the adapter and holder classes.
Lets pretend we're implementing ArrayAdapter from BaseAdapter
`class ArrayAdapter extends BaseAdapter
@Override
public View getView(int position, View view, ViewGroup parent) {

}`

Look at [The definition of ArrayAdapter.getView](http://developer.android.com/reference/android/widget/ArrayAdapter.html#getView(int, android.view.View, android.view.ViewGroup))