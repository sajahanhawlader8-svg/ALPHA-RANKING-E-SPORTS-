# ALPHA-RANKING-E-SPORTS-
FREE FIRE OFFICIAL TOURNAMENT 
import mongoose from "mongoose";

const userSchema = new mongoose.Schema({
  teamName: { type: String, required: true },
  whatsapp: { type: String, required: true },
  email: String,
  passwordHash: String,
}, { timestamps: true });

export default mongoose.model("User", userSchema);
import mongoose from "mongoose";

const categorySchema = new mongoose.Schema({
  name: { type: String, required: true },
  image: String,
}, { timestamps: true });

export default mongoose.model("Category", categorySchema);
import mongoose from "mongoose";

const tournamentSchema = new mongoose.Schema({
  title: { type: String, required: true },
  categoryId: { type: mongoose.Schema.Types.ObjectId, ref: "Category", required: true },
  entryFee: Number,
  startDate: Date,
  rules: String,
  image: String,
}, { timestamps: true });

export default mongoose.model("Tournament", tournamentSchema);
import express from "express";
import User from "../models/User.js";
import bcrypt from "bcryptjs";
import jwt from "jsonwebtoken";

const router = express.Router();

// Signup
router.post("/signup", async (req,res)=>{
  const { teamName, whatsapp, email, password } = req.body;
  const passwordHash = password ? await bcrypt.hash(password, 10) : null;
  const user = new User({ teamName, whatsapp, email, passwordHash });
  await user.save();
  res.json({ msg: "Signup successful" });
});

// Login
router.post("/login", async (req,res)=>{
  const { email, password } = req.body;
  const user = await User.findOne({ email });
  if(!user) return res.status(400).json({ msg:"User not found" });

  if(password && user.passwordHash && await bcrypt.compare(password, user.passwordHash)){
    const token = jwt.sign({ id:user._id }, process.env.JWT_SECRET||"secret");
    return res.json({ token });
  }
  res.status(400).json({ msg:"Invalid credentials" });
});

export default router;
import express from "express";
import Category from "../models/Category.js";
const router = express.Router();

// Get all
router.get("/", async (req,res)=>{
  const cats = await Category.find();
  res.json(cats);
});

// Add category
router.post("/", async (req,res)=>{
  const cat = new Category(req.body);
  await cat.save();
  res.status(201).json(cat);
});

export default router;
import express from "express";
import Tournament from "../models/Tournament.js";
const router = express.Router();

// Get tournaments by category
router.get("/:categoryId", async (req,res)=>{
  const tournaments = await Tournament.find({ categoryId: req.params.categoryId });
  res.json(tournaments);
});

// Add tournament
router.post("/", async (req,res)=>{
  const tour = new Tournament(req.body);
  await tour.save();
  res.status(201).json(tour);
});

export default router;
import express from "express";
import mongoose from "mongoose";
import cors from "cors";

import authRoutes from "./routes/auth.js";
import categoryRoutes from "./routes/categories.js";
import tournamentRoutes from "./routes/tournaments.js";

const app = express();
app.use(cors());
app.use(express.json());

app.use("/api/auth", authRoutes);
app.use("/api/categories", categoryRoutes);
app.use("/api/tournaments", tournamentRoutes);

const start = async () => {
  const uri = process.env.MONGO_URI || "mongodb://127.0.0.1:27017/paln";
  await mongoose.connect(uri);
  app.listen(process.env.PORT || 5000, ()=>console.log("Backend running"));
};
start();
import React, { useState } from "react";

export default function Signup() {
  const [teamName, setTeamName] = useState("");
  const [whatsapp, setWhatsapp] = useState("");

  const handleSignup = async () => {
    const res = await fetch("/api/auth/signup", {
      method:"POST",
      headers:{"Content-Type":"application/json"},
      body: JSON.stringify({ teamName, whatsapp })
    });
    const data = await res.json();
    alert(data.msg || "Signup done!");
  };

  return (
    <div className="max-w-sm mx-auto mt-20">
      <h2 className="text-2xl font-bold mb-4 text-center">Team Registration</h2>
      <input className="border p-2 w-full mb-2" placeholder="Team Name" value={teamName} onChange={e=>setTeamName(e.target.value)} />
      <input className="border p-2 w-full mb-2" placeholder="WhatsApp Number" value={whatsapp} onChange={e=>setWhatsapp(e.target.value)} />
      <button onClick={handleSignup} className="bg-green-600 text-white px-4 py-2 w-full rounded">Sign Up</button>
    </div>
  );
}
import React, { useEffect, useState } from "react";

export default function Categories() {
  const [categories, setCategories] = useState([]);

  useEffect(()=>{
    fetch("/api/categories").then(r=>r.json()).then(setCategories);
  },[]);

  return (
    <div className="p-6 grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
      {categories.map(cat=>(
        <div key={cat._id} className="bg-white rounded shadow p-4 text-center">
          {cat.image && <img src={cat.image} className="w-full h-32 object-cover rounded mb-2" />}
          <h2 className="text-xl font-bold">{cat.name}</h2>
        </div>
      ))}
    </div>
  );
}
import React, { useEffect, useState } from "react";

export default function Tournaments({ categoryId }) {
  const [tournaments,setTournaments] = useState([]);

  useEffect(()=>{
    fetch(`/api/tournaments/${categoryId}`)
      .then(r=>r.json())
      .then(setTournaments);
  },[categoryId]);

  return (
    <div className="p-6 grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
      {tournaments.map(tour=>(
        <div key={tour._id} className="bg-white rounded shadow p-4 text-center">
          {tour.image && <img src={tour.image} className="w-full h-32 object-cover rounded mb-2" />}
          <h2 className="text-lg font-bold">{tour.title}</h2>
          <p>Entry Fee: {tour.entryFee} ৳</p>
          <p>Start: {new Date(tour.startDate).toLocaleDateString()}</p>
        </div>
      ))}
    </div>
  );
}import React from "react";
import { BrowserRouter, Routes, Route } from "react-router-dom";
import Signup from "./pages/Signup";
import Categories from "./pages/Categories";
import Tournaments from "./pages/Tournaments";

export default function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/signup" element={<Signup />} />
        <Route path="/categories" element={<Categories />} />
        <Route path="/tournaments/:categoryId" element={<Tournaments />} />
      </Routes>
    </BrowserRouter>
  );
}

