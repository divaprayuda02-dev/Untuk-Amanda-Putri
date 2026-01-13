# Untuk-Amanda-Putri


import { useState, useRef } from "react";
import { motion } from "framer-motion";
import {
  Heart,
  ShieldCheck,
  Moon,
  Sun,
  Play,
  Pause,
  Lock,
} from "lucide-react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import confetti from "canvas-confetti";
import { QRCodeCanvas } from "qrcode.react";

export default function WebAmandaPutri() {
  const [step, setStep] = useState(1);
  const [dark, setDark] = useState(false);
  const [playing, setPlaying] = useState(false);
  const audioRef = useRef(null);

  const namaPasangan = "Amanda Putri 💖";
  const linkWeb = "ISI_DENGAN_LINK_VERCEL_KAMU";

  const startLove = () => {
    setStep(2);
    setPlaying(true);

    if (audioRef.current) {
      audioRef.current.volume = 0.6;
      audioRef.current.play();
    }

    confetti({
      particleCount: 180,
      spread: 100,
      origin: { y: 0.6 },
    });

    if (navigator.vibrate) {
      navigator.vibrate([120, 60, 120]);
    }
  };

  const toggleMusic = () => {
    if (!audioRef.current) return;
    playing ? audioRef.current.pause() : audioRef.current.play();
    setPlaying(!playing);
  };

  return (
    <div
      className={`min-h-screen flex items-center justify-center p-4 transition-all ${
        dark ? "bg-gray-900" : "bg-pink-50"
      }`}
    >
      <audio ref={audioRef} loop>
        <source src="/cinta-terakhir.mp3" type="audio/mpeg" />
      </audio>

      <Card
        className={`rounded-2xl shadow-lg w-full max-w-md ${
          dark ? "bg-gray-800 text-white" : ""
        }`}
      >
        <CardContent className="p-6 text-center space-y-4">
          {/* TOP BAR */}
          <div className="flex justify-between">
            <Button size="icon" variant="ghost" onClick={() => setDark(!dark)}>
              {dark ? <Sun /> : <Moon />}
            </Button>

            {step > 1 && (
              <Button size="icon" variant="ghost" onClick={toggleMusic}>
                {playing ? <Pause /> : <Play />}
              </Button>
            )}
          </div>

          <motion.div
            animate={{ scale: [1, 1.2, 1] }}
            transition={{ repeat: Infinity, duration: 2 }}
            className="flex justify-center"
          >
            <Heart className="w-12 h-12 text-pink-500" />
          </motion.div>

          {/* STEP 1 */}
          {step === 1 && (
            <>
              <h1 className="text-2xl font-bold text-pink-500">
                Web Bucin Teruntuk {namaPasangan}
              </h1>

              <p className="text-sm opacity-80">
                Ada rasa yang nggak main-main di sini 🤍
              </p>

              <Button
                onClick={startLove}
                className="w-full rounded-xl bg-pink-500 hover:bg-pink-600"
              >
                jangan lupa di klik yah bub 🐻
              </Button>
            </>
          )}

          {/* STEP 2 */}
          {step === 2 && (
            <>
              <ShieldCheck className="mx-auto w-10 h-10 text-green-500" />

              <p className="font-semibold text-green-400">
                Amanda Putri, kamu cinta terakhirku 🤍
              </p>

              <div className="bg-white rounded-xl p-3 text-xs text-gray-600 italic">
                “Aku ingin menjadi cinta terakhir dalam hidupmu,
                <br />
                yang menemanimu sampai akhir waktuku…”
                <br />
                <span className="not-italic font-semibold text-pink-500">
                  — Ari Lasso
                </span>
              </div>

              <Button
                onClick={() => setStep(3)}
                className="w-full rounded-xl bg-pink-500"
              >
                Buka surat cintanya 💌
              </Button>
            </>
          )}

          {/* STEP 3 – SURAT CINTA */}
          {step === 3 && (
            <>
              <Lock className="mx-auto w-10 h-10 text-pink-500" />

              <h2 className="font-bold text-pink-500">
                Surat Cinta Untuk Amanda Putri 💌
              </h2>

              <p className="text-sm opacity-80 leading-relaxed">
                Amanda,  
                <br />
                Aku nggak butuh siapa-siapa lagi selain kamu.  
                Hatiku sudah penuh, dan namamu isinya.  
                Aku jaga perasaanku, aku jaga dirimu,  
                karena cintaku ke kamu bukan main-main.
                <br /><br />
                Selama aku ada,  
                **tidak akan ada orang ketiga**.  
                Yang ada cuma aku dan kamu, sekarang dan nanti 🤍
              </p>

              <div className="pt-4">
                <p className="text-xs opacity-70 mb-2">
                  Scan ini kalau kamu mau simpan aku 🤍
                </p>
                <QRCodeCanvas value={linkWeb} size={120} />
              </div>

              <p className="text-xs font-semibold opacity-70 pt-3">
                Love you forever, Amanda 🐻💓
              </p>
            </>
          )}
        </CardContent>
      </Card>
    </div>
  );
}
