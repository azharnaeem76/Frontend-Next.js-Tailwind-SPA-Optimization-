pages/index.js
import { useState } from "react";

export default function Home() {
  const [data, setData] = useState(null);

  const fetchData = async () => {
    const res = await fetch("http://localhost:3000/auth/dashboard", {
      headers: {
        Authorization: localStorage.getItem("token"),
      },
    });
    const json = await res.json();
    setData(json);
  };

  return (
    <div className="p-10">
      <h1 className="text-3xl font-bold">Dashboard</h1>
      <button
        onClick={fetchData}
        className="bg-blue-500 text-white px-4 py-2 mt-5"
      >
        Load Data
      </button>

      {data && <pre>{JSON.stringify(data, null, 2)}</pre>}
    </div>
  );
}
