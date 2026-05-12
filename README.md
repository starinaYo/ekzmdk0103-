# Экзамен
## Шаповалов Артемий
## Вариант 23
## вот мой вариант
Выпадающий список (DropdownMenu или ExposedDropdownMenuBox) с выбором города: Москва, Санкт-Петербург, Казань, Сочи, Новосибирск. При выборе города под списком отображается информация: «Вы выбрали: [город]». По умолчанию отображается «Город не выбран».
''' Kotlin

package com.example.ekz23

import android.os.Bundle
import android.widget.ArrayAdapter
import android.widget.Spinner
import android.widget.TextView
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val spinner = findViewById<Spinner>(R.id.spinner)
        val tvResult = findViewById<TextView>(R.id.tvResult)

        val cities = listOf("Москва", "Санкт-Петербург", "Казань", "Сочи", "Новосибирск")

        val adapter = ArrayAdapter(this, android.R.layout.simple_spinner_item, cities)
        adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item)
        spinner.adapter = adapter

        spinner.onItemSelectedListener = object : android.widget.AdapterView.OnItemSelectedListener {
            override fun onItemSelected(parent: android.widget.AdapterView<*>, view: android.view.View?, position: Int, id: Long) {
                tvResult.text = "Вы выбрали: ${cities[position]}"
            }
            override fun onNothingSelected(parent: android.widget.AdapterView<*>) {}
        }
    }
}
<<<<<<< HEAD
<img src ="./images/1.png"> 
<img src ="./images/2.png"> 
<img src ="./images/3.png"> 
=======

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun CityDropdownScreen() {

    val cities = listOf("Москва", "Санкт-Петербург", "Казань", "Сочи", "Новосибирск")

    var expanded by remember { mutableStateOf(false) }
    var selectedCity by remember { mutableStateOf<String?>(null) }

    val textToShow = selectedCity?.let {
        "Вы выбрали: $it"
    } ?: "Город не выбран"

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp),
        verticalArrangement = Arrangement.Center
    ) {

        ExposedDropdownMenuBox(
            expanded = expanded,
            onExpandedChange = { expanded = !expanded }
        ) {

            OutlinedTextField(
                value = selectedCity ?: "Выберите город",
                onValueChange = {},
                readOnly = true,
                label = { Text("Город") },
                modifier = Modifier
                    .menuAnchor()
                    .fillMaxWidth()
            )

            ExposedDropdownMenu(
                expanded = expanded,
                onDismissRequest = { expanded = false }
            ) {
                cities.forEach { city ->
                    DropdownMenuItem(
                        text = { Text(city) },
                        onClick = {
                            selectedCity = city
                            expanded = false
                        }
                    )
                }
            }
        }

        Spacer(modifier = Modifier.height(20.dp))

        Text(text = textToShow)
    }
}
<img src ="./images/1.png"> 
>>>>>>> 03c75dd09be5b4963fa2a37d8d947036e87f3c00
