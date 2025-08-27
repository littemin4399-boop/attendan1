import React, { useEffect, useMemo, useRef, useState } from "react";
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";
import { Tabs, TabsContent, TabsList, TabsTrigger } from "@/components/ui/tabs";
import { Download, Camera, UserPlus, CheckCircle2, Clock, Calendar, Trash2, Save, Play, Link as LinkIcon, TestTube2 } from "lucide-react";
import * as faceapi from "face-api.js";

// =============== 常量 & 工具 ===============
const LS_KEYS = {
  students: "fs_students_v1",
  descriptors: "fs_descriptors_v1",
  attendance: "fs_attendance_v1",
  schedule: "fs_schedule_by_day_v1",
  gasUrl: "fs_google_apps_script_url_v1",
};

function loadLS(key, fallback) { try { const v = localStorage.getItem(key); return v ? JSON.parse(v) : fallback; } catch { return fallback; } }
function saveLS(key, value) { localStorage.setItem(key, JSON.stringify(value)); }
function todayStr() { const d = new Date(); return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,"0")}-${String(d.getDate()).padStart(2,"0")}`; }
function timeStr(d = new Date()) { return d.toLocaleTimeString([], {hour:"2-digit", minute:"2-digit", second:"2-digit"}); }
const WEEK_LABELS = ["周日", "周一", "周二", "周三", "周四", "周五", "周六"];

// =============== 默认课程表（周一~周五 3 节，周六 8 节） ===============
function defaultScheduleByDay() {
  const mkId = () => crypto.randomUUID();
  const weekday = [
    { id: mkId(), name: "第一节", start: "16:30", end: "17:15" },
    { id: mkId(), name: "第二节", start: "17:30", end: "18:15" },
    { id: mkId(), name: "第三节", start: "18:30", end: "19:10" },
  ];
  const saturday = [
    { id: mkId(), name: "集合",   start: "07:50", end: "08:10" },
    { id: mkId(), name: "第一节", start: "08:15", end: "09:05" },
    { id: mkId(), name: "第二节", start: "09:15", end: "10:05" },
    { id: mkId(), name: "第三节", start: "10:15", end: "11:05" },
    { id: mkId(), name: "第四节", start: "11:15", end: "12:05" },
    { id: mkId(), name: "午休",   start: "12:15", end: "12:55" },
    { id: mkId(), name: "第五节", start: "13:00", end: "13:45" },
    { id: mkId(), name: "第六节", start: "14:00", end: "14:45" },
  ];
  return { 0: [], 1: weekday, 2: weekday, 3: weekday, 4: weekday, 5: weekday, 6: saturday };
}

// =============== 主组件 ===============
export default function FaceScanAttendance() {
  const [students, setStudents] = useState(() => loadLS(LS_KEYS.students, []));
  const [descriptors, setDescriptors] = useState(() => loadLS(LS_KEYS.descriptors, {}));
  const [attendance, setAttendance] = useState(() => loadLS(LS_KEYS.attendance, {}));
  const [scheduleByDay, setScheduleByDay] = useState(() => loadLS(LS_KEYS.schedule, defaultScheduleByDay()));
  const [gasUrl, setGasUrl] = useState(() => loadLS(LS_KEYS.gasUrl, ""));

  useEffect(() => saveLS(LS_KEYS.students, students), [students]);
  useEffect(() => saveLS(LS_KEYS.descriptors, descriptors), [descriptors]);
  useEffect(() => saveLS(LS_KEYS.attendance, attendance), [attendance]);
  useEffect(() => saveLS(LS_KEYS.schedule, scheduleByDay), [scheduleByDay]);
  useEffect(() => saveLS(LS_KEYS.gasUrl, gasUrl), [gasUrl]);

  // 加载人脸模型
  const [modelsReady, setModelsReady] = useState(false);
  useEffect(() => { (async()=>{
    const url = "https://cdn.jsdelivr.net/npm/face-api.js@0.22.2/models";
    await Promise.all([
      faceapi.nets.tinyFaceDetector.loadFromUri(url),
      faceapi.nets.faceRecognitionNet.loadFromUri(url),
      faceapi.nets.faceLandmark68Net.loadFromUri(url),
    ]); setModelsReady(true); })(); }, []);

  // 当前节次（根据星期+时间）
  const currentPeriod = useMemo(() => {
    const now = new Date(); const n = now.getHours()*60+now.getMinutes(); const day = now.getDay();
    for (const p of (scheduleByDay[day]||[])) {
      const [sh,sm] = p.start.split(":").map(Number); const [eh,em] = p.end.split(":").map(Number);
      if (n >= sh*60+sm && n <= eh*60+em) return { ...p, day };
    } return null;
  }, [scheduleByDay]);

  // 学生 CRUD
  const [newStudent, setNewStudent] = useState({ name: "", className: "" });
  function addStudent() { if (!newStudent.name.trim()) return; const st = { id: crypto.randomUUID(), name: newStudent.name.trim(), className: newStudent.className.trim() }; setStudents(prev => [...prev, st]); setNewStudent({ name: "", className: "" }); }
  function deleteStudent(id) { setStudents(prev => prev.filter(s => s.id !== id)); const d={...descriptors}; delete d[id]; setDescriptors(d); }

  // 发送到 Google Sheet（Apps Script Web App）
  async function sendToGoogleSheet(payload) {
    if (!gasUrl) return { ok: false, reason: "no-url" };
    try {
      const res = await fetch(gasUrl, { method: "POST", headers: {"Content-Type":"application/json"}, body: JSON.stringify(payload) });
      const text = await res.text();
      return { ok: res.ok, text };
    } catch (e) {
      console.warn("GAS error", e); return { ok: false, reason: String(e) };
    }
  }

  // 出勤登记（本地 + 可选上传到 Google）
  async function markPresent(studentId, className, photoDataUrl) {
    const date = todayStr(); const time = timeStr();
    setAttendance(prev => {
      const day = { ...(prev[date] || {}) }; const klass = { ...(day[className] || {}) };
      if (!klass[studentId]) { klass[studentId] = { time, photoDataUrl }; day[className] = klass; return { ...prev, [date]: day }; }
      return prev;
    });

    // 同步到 Google Sheet（异步，不阻塞界面）
    const st = students.find(s => s.id === studentId);
    const payload = { date, time, className, studentId, studentName: st?.name || "", note: "auto-face-scan" };
    sendToGoogleSheet(payload);
  }

  // 导出 CSV（本地）
  function exportCSV() {
    const lines = ["日期,班级,学生姓名,学生ID,时间"];
    for (const [date, classes] of Object.entries(attendance)) {
      for (const [klass, recs] of Object.entries(classes)) {
        for (const [sid, r] of Object.entries(recs)) {
          const st = students.find(s => s.id === sid);
          lines.push([date, klass, st?.name || "(已删除)", sid, r.time].join(","));
        }
      }
    }
    const blob = new Blob([lines.join("\n")], { type: "text/csv" });
    const url = URL.createObjectURL(blob); const a = document.createElement("a");
    a.href = url; a.download = `出勤_${todayStr()}.csv`; a.click(); URL.revokeObjectURL(url);
  }

  return (
    <div className="p-6 max-w-6xl mx-auto space-y-6">
      <header className="flex items-center justify-between">
        <div>
          <h1 className="text-2xl font-bold">人脸识别考勤系统</h1>
          <p className="text-sm text-gray-500">今天: {todayStr()} • 时间: {timeStr()}</p>
        </div>
        <div className="flex gap-2">
          <Button onClick={exportCSV} className="gap-2"><Download className="w-4 h-4"/>导出 CSV</Button>
        </div>
      </header>

      <Tabs defaultValue="attendance" className="w-full">
        <TabsList className="grid grid-cols-5 w-full">
          <TabsTrigger value="attendance">考勤</TabsTrigger>
          <TabsTrigger value="enroll">录入人脸</TabsTrigger>
          <TabsTrigger value="students">学生名单</TabsTrigger>
          <TabsTrigger value="schedule">课程表</TabsTrigger>
          <TabsTrigger value="settings">设置</TabsTrigger>
        </TabsList>

        <TabsContent value="attendance"><AttendanceTab {...{ students, descriptors, markPresent, modelsReady, currentPeriod, scheduleByDay }} /></TabsContent>
        <TabsContent value="enroll"><EnrollTab {...{ students, descriptors, setDescriptors, modelsReady }} /></TabsContent>
        <TabsContent value="students"><StudentsTab {...{ students, setStudents, newStudent, setNewStudent, addStudent, deleteStudent }} /></TabsContent>
        <TabsContent value="schedule"><ScheduleTab {...{ scheduleByDay, setScheduleByDay }} /></TabsContent>
        <TabsContent value="settings"><SettingsTab {...{ gasUrl, setGasUrl }} /></TabsContent>
      </Tabs>

      {!modelsReady && (
        <Card className="border-dashed"><CardContent className="p-4 text-sm text-gray-600">正在加载人脸识别模型… 首次可能需要一点时间</CardContent></Card>
      )}

      {/* ===== Google Apps Script 说明（复制到 Apps Script 即可） =====

      1) 在 Google 表格（Google Sheet）中：扩展程序 → Apps Script
      2) 粘贴以下脚本并部署：部署 → 新部署 → 类型选“网络应用” → 访问权限：任何人

      function doPost(e) {
        const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
        const data = JSON.parse(e.postData.contents || '{}');
        const now = new Date();
        const row = [now, data.date || '', data.time || '', data.className || '', data.studentName || '', data.studentId || '', data.note || ''];
        sheet.appendRow(row);
        return ContentService.createTextOutput('OK').setMimeType(ContentService.MimeType.TEXT);
      }

      部署成功后会得到一个 URL（类似 https://script.google.com/macros/s/.../exec），把它填到“设置”页中即可。
      表头建议：A: 服务器时间  B: 日期  C: 时间  D: 班级  E: 学生姓名  F: 学生ID  G: 备注
      */}
    </div>
  );
}

// =============== 考勤页 ===============
function AttendanceTab({ students, descriptors, markPresent, modelsReady, currentPeriod, scheduleByDay }) {
  const [klass, setKlass] = useState("");
  const [statusMsg, setStatusMsg] = useState("");
  const videoRef = useRef(null); const canvasRef = useRef(null); const [running, setRunning] = useState(false);

  useEffect(() => { if (currentPeriod && !klass) setKlass(`${WEEK_LABELS[new Date().getDay()]}·${currentPeriod.name}`); }, [currentPeriod]);

  const labeledDescriptors = useMemo(() => {
    const out = [];
    for (const s of students) { const ds = descriptors[s.id]; if (ds?.length) out.push(new faceapi.LabeledFaceDescriptors(s.id, ds.map(f => new Float32Array(f)))); }
    return out; }, [descriptors, students]);
  const faceMatcher = useMemo(() => labeledDescriptors.length ? new faceapi.FaceMatcher(labeledDescriptors, 0.55) : null, [labeledDescriptors]);

  async function startCam() {
    const stream = await navigator.mediaDevices.getUs
