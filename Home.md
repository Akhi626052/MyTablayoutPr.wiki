Welcome to the MyTablayoutPr wiki!

Value/themes

    <!-- for text -->
    <style name="AppTabTextAppearance" parent="TextAppearance.Design.Tab">
        <item name="android:textSize">15sp</item>
        <item name="android:textColor">@color/black</item>
        <item name="fontFamily">@font/roboto_bold</item>
        <item name="textAllCaps">false</item>
    </style>





    <style name="AppTabLayout" parent="Widget.Design.TabLayout">
    <item name="android:layout_width">match_parent</item>
    <item name="tabIndicatorHeight">0dp</item>
    <item name="tabPaddingStart">6dp</item>
    <item name="tabPaddingEnd">6dp</item>
    <item name="tabTextAppearance">@style/AppTabTextAppearance</item>
    <item name="tabSelectedTextColor">@color/white</item>
    <item name="fontFamily">@font/roboto_medium</item>
    <item name="selectableItemBackground">@drawable/tab_bg_2</item>
    </style>