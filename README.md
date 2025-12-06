import { useState } from "react";
import "./App.css";

export default function App() {
  const [todo, setTodo] = useState("");
  const [list, setList] = useState([]);
  const [filter, setFilter] = useState("all");
  const [dark, setDark] = useState(false);

  const getEmoji = (text) => {
    text = text.toLowerCase();

    if (text.includes("study") || text.includes("homework")) return "📚";
    if (text.includes("gym") || text.includes("workout")) return "💪";
    if (text.includes("meeting")) return "📅";
    if (text.includes("buy") || text.includes("shop")|| text.includes("grocery")) return "🛒";
    if (text.includes("sleep")) return "🛌🏻";
    if (text.includes("code") || text.includes("program")|| text.includes("coding")) return "👨‍💻";
    if (text.includes("clean")) return "🧹";
    if (text.includes("breakfast")) return "🍳";
    if (text.includes("brunch") || text.includes("lunch") || text.includes("dinner") ) return "🍽️";
    if (text.includes("yoga") || text.includes("meditation")) return "🧘🏻";
    if (text.includes("skin care")) return "💆🏻‍♀️";
    return "📝";
  };

  const addTodo = () => {
    if (!todo.trim()) return;

    setList([
      ...list,
      { text: todo, emoji: getEmoji(todo), completed: false },
    ]);

    setTodo("");
  };

  const toggleComplete = (i) => {
    const updated = [...list];
    updated[i].completed = !updated[i].completed;
    setList(updated);
  };

  const deleteTodo = (i) => {
    setList(list.filter((_, idx) => idx !== i));
  };

  const filteredList = list.filter((item) => {
    if (filter === "active") return !item.completed;
    if (filter === "completed") return item.completed;
    return true;
  });

  return (
    <div className={dark ? "page dark" : "page"}>
      <div className="todo-box">
        <div className="top-section">
          <h1> 🥺 Daily Task To Be Completed At Any Cost </h1>

          <button className="mode-toggle" onClick={() => setDark(!dark)}>
            {dark ? " 🤡 Light Mode" : " ☠️ Dark Mode"}
          </button>
        </div>

        <div className="input-area">
          <input
            value={todo}
            onChange={(e) => setTodo(e.target.value)}
            placeholder="Write your task..."
          />
          <button onClick={addTodo}>Add</button>
        </div>

        <div className="filters">
          <button className={filter === "all" ? "active" : ""} onClick={() => setFilter("all")}>All</button>
          <button className={filter === "active" ? "active" : ""} onClick={() => setFilter("active")}>Active</button>
          <button className={filter === "completed" ? "active" : ""} onClick={() => setFilter("completed")}>Completed</button>
        </div>

        <ul className="todo-list">
          {filteredList.map((item, index) => (
            <li key={index} className={item.completed ? "completed" : ""}>
              <span onClick={() => toggleComplete(index)}>
                {item.completed ? "✔" : "○"} {item.emoji} {item.text}
              </span>

              <button className="delete-btn" onClick={() => deleteTodo(index)}>
                ✖
              </button>
            </li>
          ))}
        </ul>

        {filteredList.length === 0 && (
          <p className="no-tasks">No tasks available.</p>
        )}
      </div>
    </div>
  );
}
