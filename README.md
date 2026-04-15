# NKL-digital-
import React from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Textarea } from "@/components/ui/textarea";

export default function LandingPage() {
  return (
    <div className="font-sans">

      {/* Hero Section */}
      <section className="bg-gradient-to-r from-black to-gray-900 text-white py-24 text-center">
        <h1 className="text-5xl md:text-6xl font-bold leading-tight">
          Grow Your Business with Proven SEO & Ads 🚀
        </h1>
        <p className="mt-6 text-lg max-w-2xl mx-auto">
          Helping brands achieve 200%–2700% growth using data-driven SEO & paid marketing strategies.
        </p>
        <div className="mt-8 flex justify-center gap-4">
          <Button className="px-6 py-3 text-lg">Get Free SEO Audit</Button>
          <a href="https://wa.me/917795249074?text=Hi%20I%20need%20SEO%20services">
            <Button variant="outline" className="px-6 py-3 text-lg">WhatsApp Now</Button>
          </a>
        </div>
      </section>

      {/* Social Proof */}
      <section className="py-10 text-center bg-gray-50">
        <p className="text-lg font-medium">Trusted by 50+ Businesses | 5+ Years Experience | Proven ROI</p>
      </section>

      {/* Services */}
      <section className="py-20 px-6 text-center">
        <h2 className="text-4xl font-semibold mb-12">Services We Offer</h2>
        <div className="grid md:grid-cols-3 gap-8">

          {["SEO Optimization","Google Ads (PPC)","Meta Ads","Content Writing","Website Development","Local SEO"].map((service, i) => (
            <Card key={i} className="shadow-lg hover:shadow-xl transition">
              <CardContent>
                <h3 className="font-bold text-xl">{service}</h3>
                <p className="mt-2 text-sm">ROI-focused execution for measurable growth.</p>
              </CardContent>
            </Card>
          ))}

        </div>
      </section>

      {/* Results */}
      <section className="bg-black text-white py-20 px-6 text-center">
        <h2 className="text-4xl font-semibold mb-12">Results That Speak</h2>
        <div className="grid md:grid-cols-3 gap-8">
          {["2700% Traffic Growth","1800% Session Growth","100K+ Impressions","44+ Keywords Ranked","#1 Rankings Achieved","300% Avg Growth"].map((item, i) => (
            <Card key={i} className="bg-gray-900 text-white">
              <CardContent>
                <h3 className="text-2xl font-bold">{item}</h3>
              </CardContent>
            </Card>
          ))}
        </div>
      </section>

      {/* Portfolio */}
      <section className="py-20 px-6 text-center">
        <h2 className="text-4xl font-semibold mb-6">Portfolio</h2>
        <p className="mb-10 text-gray-600 max-w-2xl mx-auto">
          Real results from projects handled in previous company (client names confidential).
        </p>
        <div className="grid md:grid-cols-3 gap-8">

          <Card className="shadow">
            <CardContent>
              <h3 className="font-bold text-lg">SEO Growth</h3>
              <p>44+ keywords on Page 1</p>
              <p>#1 rankings achieved</p>
            </CardContent>
          </Card>

          <Card className="shadow">
            <CardContent>
              <h3 className="font-bold text-lg">Traffic Scaling</h3>
              <p>200%–2700% traffic increase</p>
              <p>Consistent organic growth</p>
            </CardContent>
          </Card>

          <Card className="shadow">
            <CardContent>
              <h3 className="font-bold text-lg">Search Visibility</h3>
              <p>100K+ impressions</p>
              <p>Higher SERP visibility</p>
            </CardContent>
          </Card>

        </div>
      </section>

      {/* CTA */}
      <section className="bg-gradient-to-r from-gray-900 to-black text-white py-20 text-center">
        <h2 className="text-4xl font-bold">Want Similar Results for Your Business?</h2>
        <p className="mt-4">Get a FREE SEO Audit & Growth Plan</p>
        <Button className="mt-6 px-8 py-3 text-lg">Start Now</Button>
      </section>

      {/* Contact */}
      <section className="py-20 px-6 text-center">
        <h2 className="text-3xl font-semibold">Get in Touch</h2>
        <div className="max-w-md mx-auto mt-6 space-y-4">
          <Input placeholder="Your Name" />
          <Input placeholder="Your Email" />
          <Textarea placeholder="Your Website" />
          <Button className="w-full">Submit</Button>
        </div>
      </section>

      {/* Sticky WhatsApp */}
      <a
        href="https://wa.me/917795249074?text=Hi%20I%20want%20SEO%20services"
        target="_blank"
        rel="noopener noreferrer"
        className="fixed bottom-6 right-6 bg-green-500 hover:bg-green-600 text-white px-5 py-3 rounded-full shadow-xl"
      >
        💬 WhatsApp
      </a>

      <footer className="text-center py-6 text-sm bg-gray-100">
        © 2026 NLK Digital Growth
      </footer>

    </div>
  );
}
