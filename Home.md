Welcome to the TAURI-NOTES wiki!

### Basic Usage
app-folder/src/app/page.tsx
```vim
import Greet from './greet';

export default function Home() {
  return (
    <main className="flex min-h-screen flex-col items-center justify-between p-24">
        <Greet />                                               {/* Component  */}
    </main>
  )
}
```
app-folder/src/app/greet.tsx
```vim
'use client';

import { useEffect, useState } from 'react';
import { invoke } from '@tauri-apps/api/tauri';                  //tauri INVOKE command

export default function Greet() {
        const [greeting, setGreeting] = useState('');

        useEffect(()=>{
                invoke('hello_greet', { name: 'John Scena !' })  //'hello_greet', function in main.rs
                .then(result=> setGreeting(result))
                .catch(console.error)
        },[])

        return <div>{ greeting }</div>;
}
```
app-folder/src-tauri/src/main.rs
```vim
// Prevents additional console window on Windows in release, DO NOT REMOVE!!
#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]

fn main() {
  tauri::Builder::default()
    .invoke_handler(tauri::generate_handler![
        hello_greet                                    //Add hello_greet function here to expose the function in frontend
    ])
    .run(tauri::generate_context!())
    .expect("error while running tauri application");
}

#[tauri::command]                                     //tauri command macro, set the function to call in frontend
fn hello_greet(name: &str) -> String {                //hello_greet function we called
    format!("Hello, {}", name)
}
```