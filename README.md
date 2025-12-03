# R-alps
import React, { useState } from "react";

// Single-file React component for a VTC booking site (France & Switzerland)
// Tailwind CSS classes used (assumes Tailwind is configured in the app).
// Replace the sample images with your own or remote URLs as desired.

export default function VTCBookingSite() {
  const [form, setForm] = useState({
    pickup: "Chamonix, France",
    dropoff: "Geneva, Switzerland",
    date: "",
    time: "",
    passengers: 1,
    vehicle: "Berline",
    comments: "",
  });
  const [estimate, setEstimate] = useState(null);
  const [booked, setBooked] = useState(false);

  // Example gallery images (mountains & snow). Replace with higher-res images if needed.
  const gallery = [
    "https://images.unsplash.com/photo-1519817650390-64a93db511aa?w=1200&q=80", // snowy ridge
    "https://images.unsplash.com/photo-1482192596544-9eb780fc7f66?w=1200&q=80", // alpine village
    "https://images.unsplash.com/photo-1508264165352-c88f46d4d9c1?w=1200&q=80", // mountain range
    "https://images.unsplash.com/photo-1482192596544-5b9d6b9b2d09?w=1200&q=80", // snowy road
  ];

  function handleChange(e) {
    const { name, value } = e.target;
    setForm((s) => ({ ...s, [name]: value }));
  }

  // Very simple price estimator: distance approximated by region, not exact.
  function estimatePrice() {
    // crude logic: short (0-60km) 60-120 120+
    const base = form.vehicle === "Berline" ? 50 : form.vehicle === "Van" ? 80 : 100;
    // if crossing border add fee
    const crossBorder = form.pickup.includes("France") && form.dropoff.includes("Switzerland") ||
                        form.pickup.includes("Switzerland") && form.dropoff.includes("France");
    const multiplier = crossBorder ? 1.35 : 1;
    const pax = Math.max(1, Number(form.passengers) || 1);
    const price = Math.round((base + pax * 10) * multiplier);
    setEstimate(price);
  }

  function submitBooking(e) {
    e.preventDefault();
    // In a real app you would POST to an API here.
    setBooked(true);
  }

  return (
    <div className="min-h-screen bg-gradient-to-b from-sky-50 to-white text-gray-900">
      <header className="max-w-6xl mx-auto p-6 flex items-center justify-between">
        <div className="flex items-center gap-4">
          <div className="w-12 h-12 bg-white rounded-full shadow flex items-center justify-center text-xl font-bold">V</div>
          <div>
            <h1 className="text-2xl font-semibold">AlpesVTC</h1>
            <p className="text-sm text-gray-600">Transport VTC — France ↔︎ Suisse</p>
          </div>
        </div>
        <nav className="hidden md:flex gap-6 text-sm text-gray-700">
          <a href="#book">Réserver</a>
          <a href="#services">Services</a>
          <a href="#gallery">Galerie</a>
          <a href="#contact">Contact</a>
        </nav>
      </header>

      <main className="max-w-6xl mx-auto p-6 grid gap-8 md:grid-cols-3">
        {/* Left: hero + gallery */}
        <section className="md:col-span-2">
          <div className="rounded-2xl overflow-hidden shadow-lg mb-6">
            <img src={gallery[0]} alt="Montagne enneigée" className="w-full h-72 object-cover" />
            <div className="p-6 bg-white">
              <h2 className="text-2xl font-bold">Voyage confortable entre France et Suisse</h2>
              <p className="mt-2 text-gray-600">Chauffeurs professionnels, véhicules premium et trajet sécurisé — hiver en montagne, routes enneigées maîtrisées.</p>
              <div className="mt-4 flex gap-3">
                <a href="#book" className="inline-block px-4 py-2 bg-blue-600 text-white rounded-md">Réserver maintenant</a>
                <a href="#services" className="inline-block px-4 py-2 border border-gray-200 rounded-md">Voir services</a>
              </div>
            </div>
          </div>

          <div id="gallery" className="grid grid-cols-2 gap-4">
            {gallery.map((src, i) => (
              <div key={i} className="rounded-xl overflow-hidden shadow-sm">
                <img src={src} alt={`Galerie ${i+1}`} className="w-full h-40 object-cover" />
              </div>
            ))}
          </div>
        </section>

        {/* Right: booking form */}
        <aside id="book" className="bg-white p-6 rounded-2xl shadow">
          <h3 className="text-xl font-semibold mb-2">Formulaire de réservation</h3>
          {booked ? (
            <div className="p-4 bg-green-50 rounded-md">
              <p className="font-medium">Réservation confirmée ✅</p>
              <p className="mt-2 text-sm text-gray-700">Merci — un e-mail de confirmation aurait été envoyé (simulation).</p>
            </div>
          ) : (
            <form onSubmit={submitBooking} className="space-y-3">
              <label className="block">
                <span className="text-sm text-gray-700">Lieu de départ</span>
                <input name="pickup" value={form.pickup} onChange={handleChange} className="mt-1 block w-full rounded-md border-gray-200 shadow-sm p-2" />
              </label>

              <label className="block">
                <span className="text-sm text-gray-700">Destination</span>
                <input name="dropoff" value={form.dropoff} onChange={handleChange} className="mt-1 block w-full rounded-md border-gray-200 shadow-sm p-2" />
              </label>

              <div className="grid grid-cols-2 gap-2">
                <label>
                  <span className="text-sm text-gray-700">Date</span>
                  <input type="date" name="date" value={form.date} onChange={handleChange} className="mt-1 block w-full rounded-md border-gray-200 shadow-sm p-2" />
                </label>
                <label>
                  <span className="text-sm text-gray-700">Heure</span>
                  <input type="time" name="time" value={form.time} onChange={handleChange} className="mt-1 block w-full rounded-md border-gray-200 shadow-sm p-2" />
                </label>
              </div>

              <label>
                <span className="text-sm text-gray-700">Passagers</span>
                <input type="number" name="passengers" min="1" value={form.passengers} onChange={handleChange} className="mt-1 block w-24 rounded-md border-gray-200 shadow-sm p-2" />
              </label>

              <label>
                <span className="text-sm text-gray-700">Véhicule</span>
                <select name="vehicle" value={form.vehicle} onChange={handleChange} className="mt-1 block w-full rounded-md border-gray-200 shadow-sm p-2">
                  <option>Berline</option>
                  <option>Van</option>
                  <option>Executive</option>
                </select>
              </label>

              <label>
                <span className="text-sm text-gray-700">Commentaires</span>
                <textarea name="comments" value={form.comments} onChange={handleChange} className="mt-1 block w-full rounded-md border-gray-200 shadow-sm p-2" rows={3} />
              </label>

              <div className="flex gap-2">
                <button type="button" onClick={estimatePrice} className="px-3 py-2 bg-gray-100 rounded-md">Estimer le prix</button>
                <button type="submit" className="px-3 py-2 bg-blue-600 text-white rounded-md">Confirmer la réservation</button>
              </div>

              {estimate && (
                <div className="mt-2 p-3 rounded-md bg-yellow-50">
                  <p className="text-sm">Estimation : <strong>{estimate} €</strong></p>
                  <p className="text-xs text-gray-600">Estimation approximative — prix final dépendra du trajet exact et des conditions (péages, frontières, météo).</p>
                </div>
              )}
            </form>
          )}

          <div id="contact" className="mt-6 text-sm text-gray-600">
            <p>Service client : +33 6 12 34 56 78</p>
            <p>Opérations : info@alpesvtc.example</p>
            <p className="mt-2 text-xs">Conduite hivernale assurée — chauffeurs formés aux conditions montagneuses et équipements hiver (pneus neige / chaînes si nécessaire).</p>
          </div>
        </aside>
      </main>

      <footer className="max-w-6xl mx-auto p-6 text-center text-xs text-gray-500">
        © {new Date().getFullYear()} AlpesVTC — Transport VTC France & Suisse. Usage démo : connectez une API de paiement et back-end pour production.
      </footer>
    </div>
  );
}
