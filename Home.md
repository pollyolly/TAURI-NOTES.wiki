Welcome to the TAURI-NOTES wiki!

### Basic Usage
app-folder/src/app/page.tsx
```vim
import Greet from './greet';

export default function Home() {
  return (
    <main className="flex min-h-screen flex-col items-center justify-between p-24">
        <Greet />
    </main>
  )
}
```
app-folder/src/app/greet.tsx
```vim
'use client';

import { useEffect, useState } from 'react';
import { invoke } from '@tauri-apps/api/tauri';

export default function Greet() {
        const [greeting, setGreeting] = useState('');

        useEffect(()=>{
                invoke('hello_greet', { name: 'John Scena !' })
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
        hello_greet
    ])
    .run(tauri::generate_context!())
    .expect("error while running tauri application");
}

#[tauri::command]
fn hello_greet(name: &str) -> String {
    format!("Hello, {}", name)
}
```