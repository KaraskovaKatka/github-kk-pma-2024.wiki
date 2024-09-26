<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <!-- Pole pro zadání jména -->
    <EditText
        android:id="@+id/jmeno"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Zadejte jméno"
        android:layout_marginBottom="8dp"/>

    <!-- Pole pro zadání příjmení -->
    <EditText
        android:id="@+id/prijmeni"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Zadejte příjmení"
        android:layout_marginBottom="8dp"/>

    <!-- Pole pro zadání obce -->
    <EditText
        android:id="@+id/obec"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Zadejte obec"
        android:layout_marginBottom="8dp"/>

    <!-- Pole pro zadání věku -->
    <EditText
        android:id="@+id/vek"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Věk"
        android:inputType="number"
        android:layout_marginBottom="16dp"/>

    <!-- Horizontální rozložení pro tlačítka Odeslat a Vymazat -->
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:gravity="center"
        android:layout_marginBottom="16dp">

        <!-- Tlačítko Odeslat -->
        <Button
            android:id="@+id/odeslat"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:text="Odeslat"
            android:backgroundTint="#6a1b9a"
            android:textColor="#FFFFFF"
            android:layout_marginEnd="8dp"/>

        <!-- Tlačítko Vymazat -->
        <Button
            android:id="@+id/vymazat"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:text="Vymazat"
            android:backgroundTint="#d32f2f"
            android:textColor="#FFFFFF"/>
    </LinearLayout>

    <!-- Modrý textový blok -->
    <TextView
        android:id="@+id/modry_text"
        android:layout_width="match_parent"
        android:layout_height="100dp"
        android:background="#00BCD4"
        android:text="text"
        android:textColor="#000000"
        android:padding="8dp"/>
</LinearLayout>