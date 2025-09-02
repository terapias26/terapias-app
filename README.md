import React, { useEffect, useMemo, useState } from "react";
import { Download, LogOut, Plus, Shield, UserPlus, Users, Filter, Trash2, CalendarDays } from "lucide-react";
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Textarea } from "@/components/ui/textarea";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";

// --- Utilidades de almacenamiento ---
const LS_KEYS = {
  usuarios: "ctl_usuarios",
  pacientes: "ctl_pacientes",
  sesiones: "ctl_sesiones",
  activo: "ctl_usuario_activo",
};

const defaultUsers = [
  { usuario: "admin", rol: "Administrador", password: "admin" },
  { usuario: "editor", rol: "Editor", password: "editor" },
];

function loadLS(key, fallback) {
  try {
    const raw = localStorage.getItem(key);
    return raw ? JSON.parse(raw) : fallback;
  } catch {
    return fallback;
  }
}
function saveLS(key, value) {
  localStorage.setItem(key, JSON.stringify(value));
}

// --- Componentes auxiliares ---
const Badge = ({ children, className = "" }) => (
  <span className={`inline-flex items-center rounded-2xl px-2 py-0.5 text-xs font-medium bg-gray-100 ${className}`}>{children}</span>
);

const Section = ({ title, icon, children, actions }) => (
  <Card className="shadow-sm">
    <CardHeader className="flex flex-row items-center justify-between space-y-0 pb-2">
      <div className="flex items-center gap-2">
        {icon}
        <CardTitle className="text-xl font-semibold">{title}</CardTitle>
      </div>
      <div className="flex items-center gap-2">{actions}</div>
    </CardHeader>
    <CardContent>{children}</CardContent>
  </Card>
);

// --- Login ---
function Login({ onLogin }) {
  const [usuario, setUsuario] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");

  const handleSubmit = (e) => {
    e.preventDefault();
    const usuarios = loadLS(LS_KEYS.usuarios, defaultUsers);
    const found = usuarios.find((u) => u.usuario === usuario && u.password === password);
    if (found) {
      saveLS(LS_KEYS.activo, found);
      onLogin(found);
    } else {
      setError("Usuario o contraseña incorrectos");
    }
  };

  return (
    <div className="min-h-screen grid place-items-center bg-gray-50 p-4">
      <Card className="w-full max-w-md">
        <CardHeader>
          <CardTitle className="text-2xl">Ingreso al sistema</CardTitle>
        </CardHeader>
        <CardContent>
          <form className="space-y-4" onSubmit={handleSubmit}>
            <div className="space-y-2">
              <Label>Usuario</Label>
              <Input value={usuario} onChange={(e) => setUsuario(e.target.value)} placeholder="admin" required />
            </div>
            <div className="space-y-2">
              <Label>Contraseña</Label>
              <Input type="password" value={password} onChange={(e) => setPassword(e.target.value)} placeholder="••••••" required />
            </div>
            {error && <p className="text-sm text-red-600">{error}</p>}
            <Button type="submit" className="w-full">Entrar</Button>
            <p className="text-xs text-gray-500">Usuarios de prueba: admin/admin y editor/editor</p>
          </form>
        </CardContent>
      </Card>
    </div>
  );
}

// --- Gestión de usuarios (solo admin) ---
function Usuarios({ currentUser }) {
  const [usuarios, setUsuarios] = useState(loadLS(LS_KEYS.usuarios, defaultUsers));
  const [usuario, setUsuario] = useState("");
  const [password, setPassword] = useState("");
  const [rol, setRol] = useState("Editor");

  useEffect(() => saveLS(LS_KEYS.usuarios, usuarios), [usuarios]);

  const addUser = (e) => {
    e.preventDefault();
    if (!usuario || !password) return;
    if (usuarios.some(u => u.usuario === usuario)) return alert("Ese usuario ya existe");
    setUsuarios([...usuarios, { usuario, password, rol }]);
    setUsuario(""); setPassword(""); setRol("Editor");
  };

  const removeUser = (u) => {
    if (u.usuario === currentUser.usuario) return alert("No puedes borrar tu propio usuario");
    setUsuarios(usuarios.filter(x => x.usuario !== u.usuario));
  };

  if (currentUser.rol !== "Administrador") {
    return (
      <Section title="Usuarios" icon={<Users className="w-5 h-5" />}>
        <p className="text-sm text-gray-600">Solo el <b>Administrador</b> puede gestionar usuarios.</p>
      </Section>
    );
  }

  return (
    <Section
      title="Usuarios"
      icon={<Users className="w-5 h-5" />}
      actions={<Badge className="bg-emerald-50 text-emerald-700"><Shield className="w-3 h-3 mr-1"/>Admin</Badge>}
    >
      <form className="grid grid-cols-1 md:grid-cols-4 gap-3" onSubmit={addUser}>
        <div>
          <Label>Usuario</Label>
          <Input value={usuario} onChange={(e) => setUsuario(e.target.value)} required />
        </div>
        <div>
          <Label>Contraseña</Label>
          <Input value={password} onChange={(e) => setPassword(e.target.value)} required />
        </div>
        <div>
          <Label>Rol</Label>
          <Select value={rol} onValueChange={setRol}>
            <SelectTrigger><SelectValue placeholder="Rol" /></SelectTrigger>
            <SelectContent>
              <SelectItem value="Administrador">Administrador</SelectItem>
              <SelectItem value="Editor">Editor</SelectItem>
            </SelectContent>
          </Select>
        </div>
        <div className="flex items-end">
          <Button type="submit" className="w-full"><UserPlus className="w-4 h-4 mr-2"/>Agregar</Button>
        </div>
      </form>

      <div className="mt-4 grid gap-2">
        {usuarios.map((u) => (
          <div key={u.usuario} className="flex items-center justify-between rounded-2xl border p-3">
            <div className="flex items-center gap-3">
              <Badge className={u.rol === "Administrador" ? "bg-indigo-50 text-indigo-700" : "bg-gray-100"}>{u.rol}</Badge>
              <span className="font-medium">{u.usuario}</span>
            </div>
            <Button variant="destructive" size="sm" onClick={() => removeUser(u)}><Trash2 className="w-4 h-4 mr-1"/>Eliminar</Button>
          </div>
        ))}
      </div>
    </Section>
  );
}

// --- Gestión de pacientes ---
function Pacientes() {
  const [pacientes, setPacientes] = useState(loadLS(LS_KEYS.pacientes, [
    { id: 1, nombre: "Ejemplo Uno", documento: "12345678", nacimiento: "" },
    { id: 2, nombre: "Ejemplo Dos", documento: "98765432", nacimiento: "" },
  ]));

  const [nombre, setNombre] = useState("");
  const [documento, setDocumento] = useState("");
  const [nacimiento, setNacimiento] = useState("");

  useEffect(() => saveLS(LS_KEYS.pacientes, pacientes), [pacientes]);

  const addPaciente = (e) => {
    e.preventDefault();
    if (!nombre || !documento) return;
    const id = pacientes.length ? Math.max(...pacientes.map(p => p.id)) + 1 : 1;
    setPacientes([...pacientes, { id, nombre, documento, nacimiento }]);
    setNombre(""); setDocumento(""); setNacimiento("");
  };

  const removePaciente = (id) => {
    setPacientes(pacientes.filter(p => p.id !== id));
  };

  return (
    <Section title="Pacientes" icon={<Users className="w-5 h-5" />}>
      <form onSubmit={addPaciente} className="grid grid-cols-1 md:grid-cols-6 gap-3">
        <div className="md:col-span-2">
          <Label>Nombre completo</Label>
          <Input value={nombre} onChange={(e) => setNombre(e.target.value)} placeholder="Nombre y apellidos" required />
        </div>
        <div>
          <Label>Documento</Label>
          <Input value={documento} onChange={(e) => setDocumento(e.target.value)} placeholder="CC/TI/Pasaporte" required />
        </div>
        <div>
          <Label>Fecha de nacimiento</Label>
          <Input type="date" value={nacimiento} onChange={(e) => setNacimiento(e.target.value)} />
        </div>
        <div className="md:col-span-2 flex items-end">
          <Button type="submit" className="w-full"><Plus className="w-4 h-4 mr-2"/>Agregar paciente</Button>
        </div>
      </form>

      <div className="mt-4 grid gap-2">
        {pacientes.map(p => (
          <div key={p.id} className="flex items-center justify-between border rounded-2xl p-3">
            <div>
              <p className="font-medium">{p.nombre}</p>
              <p className="text-xs text-gray-500">Doc: {p.documento} {p.nacimiento && `· Nac: ${p.nacimiento}`}</p>
            </div>
            <Button variant="destructive" size="sm" onClick={() => removePaciente(p.id)}><Trash2 className="w-4 h-4 mr-1"/>Eliminar</Button>
          </div>
        ))}
      </div>
    </Section>
  );
}

// --- Registro de sesiones ---
function RegistroSesiones({ currentUser }) {
  const [pacientes] = useState(loadLS(LS_KEYS.pacientes, []));
  const [sesiones, setSesiones] = useState(loadLS(LS_KEYS.sesiones, []));

  const [form, setForm] = useState({
    pacienteId: "",
    documento: "",
    nombre: "",
    tipo: "Fonoaudiología",
    fecha: "",
    asistencia: "Asistió",
    doble: "No",
    noVinoMas: "No",
    observaciones: "",
  });
  const [filtro, setFiltro] = useState({ texto: "", tipo: "", asistencia: "", mes: "", noVinoMas: "" });

  useEffect(() => saveLS(LS_KEYS.sesiones, sesiones), [sesiones]);

  // Sincroniza nombre/documento al elegir paciente
  useEffect(() => {
    const p = pacientes.find(x => String(x.id) === String(form.pacienteId));
    if (p) setForm(prev => ({ ...prev, nombre: p.nombre, documento: p.documento }));
  }, [form.pacienteId, pacientes]);

  const addSesion = (e) => {
    e.preventDefault();
    if (!form.pacienteId || !form.fecha) return alert("Selecciona paciente y fecha");
    const id = sesiones.length ? Math.max(...sesiones.map(s => s.id)) + 1 : 1;
    setSesiones([
      { id, ...form, usuario: currentUser.usuario },
      ...sesiones,
    ]);
    // limpiar
    setForm({ ...form, fecha: "", asistencia: "Asistió", doble: "No", observaciones: "" });
  };

  const removeSesion = (id) => setSesiones(sesiones.filter(s => s.id !== id));

  const sesionesFiltradas = useMemo(() => {
    return sesiones.filter(s => {
      const matchTexto = filtro.texto
        ? (s.nombre?.toLowerCase().includes(filtro.texto.toLowerCase()) || s.documento?.includes(filtro.texto))
        : true;
      const matchTipo = filtro.tipo ? s.tipo === filtro.tipo : true;
      const matchAsis = filtro.asistencia ? s.asistencia === filtro.asistencia : true;
      const matchNVino = filtro.noVinoMas ? s.noVinoMas === filtro.noVinoMas : true;
      const matchMes = filtro.mes ? (s.fecha?.slice(0,7) === filtro.mes) : true; // YYYY-MM
      return matchTexto && matchTipo && matchAsis && matchNVino && matchMes;
    });
  }, [sesiones, filtro]);

  const exportCSV = () => {
    const headers = [
      "ID Registro","ID Paciente","Nombre","Documento","Tipo de terapia","Fecha","Asistencia","Sesión doble","No vino más","Usuario","Observaciones"
    ];
    const rows = sesionesFiltradas.map(s => [s.id, s.pacienteId, s.nombre, s.documento, s.tipo, s.fecha, s.asistencia, s.doble, s.noVinoMas, s.usuario, (s.observaciones||"").replace(/\n/g, " ")]);
    const csv = [headers.join(","), ...rows.map(r => r.map(x => `"${String(x ?? "").replace(/"/g,'""')}"`).join(","))].join("\n");
    const blob = new Blob([csv], { type: "text/csv;charset=utf-8;" });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url; a.download = `sesiones_${new Date().toISOString().slice(0,10)}.csv`;
    document.body.appendChild(a); a.click(); document.body.removeChild(a);
  };

  return (
    <Section
      title="Registro de sesiones"
      icon={<CalendarDays className="w-5 h-5" />}
      actions={
        <>
          <Button variant="outline" onClick={exportCSV}><Download className="w-4 h-4 mr-2"/>Exportar CSV</Button>
        </>
      }
    >
      <form onSubmit={addSesion} className="grid grid-cols-1 md:grid-cols-12 gap-3">
        <div className="md:col-span-3">
          <Label>Paciente</Label>
          <Select value={String(form.pacienteId)} onValueChange={(v) => setForm({ ...form, pacienteId: v })}>
            <SelectTrigger><SelectValue placeholder="Selecciona..."/></SelectTrigger>
            <SelectContent>
              {pacientes.map(p => (
                <SelectItem key={p.id} value={String(p.id)}>{p.nombre} · {p.documento}</SelectItem>
              ))}
            </SelectContent>
          </Select>
        </div>
        <div className="md:col-span-2">
          <Label>Tipo de terapia</Label>
          <Select value={form.tipo} onValueChange={(v) => setForm({ ...form, tipo: v })}>
            <SelectTrigger><SelectValue /></SelectTrigger>
            <SelectContent>
              <SelectItem value="Fonoaudiología">Fonoaudiología</SelectItem>
              <SelectItem value="Ocupacional">Ocupacional</SelectItem>
            </SelectContent>
          </Select>
        </div>
        <div className="md:col-span-2">
          <Label>Fecha</Label>
          <Input type="date" value={form.fecha} onChange={(e) => setForm({ ...form, fecha: e.target.value })} required />
        </div>
        <div className="md:col-span-2">
          <Label>Asistencia</Label>
          <Select value={form.asistencia} onValueChange={(v) => setForm({ ...form, asistencia: v })}>
            <SelectTrigger><SelectValue /></SelectTrigger>
            <SelectContent>
              <SelectItem value="Asistió">Asistió</SelectItem>
              <SelectItem value="No asistió">No asistió</SelectItem>
            </SelectContent>
          </Select>
        </div>
        <div>
          <Label>Sesión doble</Label>
          <Select value={form.doble} onValueChange={(v) => setForm({ ...form, doble: v })}>
            <SelectTrigger><SelectValue /></SelectTrigger>
            <SelectContent>
              <SelectItem value="Sí">Sí</SelectItem>
              <SelectItem value="No">No</SelectItem>
            </SelectContent>
          </Select>
        </div>
        <div>
          <Label>No vino más</Label>
          <Select value={form.noVinoMas} onValueChange={(v) => setForm({ ...form, noVinoMas: v })}>
            <SelectTrigger><SelectValue /></SelectTrigger>
            <SelectContent>
              <SelectItem value="Sí">Sí</SelectItem>
              <SelectItem value="No">No</SelectItem>
            </SelectContent>
          </Select>
        </div>
        <div className="md:col-span-12">
          <Label>Observaciones</Label>
          <Textarea value={form.observaciones} onChange={(e) => setForm({ ...form, observaciones: e.target.value })} placeholder="Notas clínicas, motivos de inasistencia, etc." />
        </div>
        <div className="md:col-span-12 flex justify-end">
          <Button type="submit"><Plus className="w-4 h-4 mr-2"/>Registrar sesión</Button>
        </div>
      </form>

      {/* Filtros */}
      <div className="mt-6 p-4 rounded-2xl border">
        <div className="flex items-center gap-2 mb-3"><Filter className="w-4 h-4"/><span className="text-sm font-medium">Filtros</span></div>
        <div className="grid grid-cols-1 md:grid-cols-12 gap-3">
          <div className="md:col-span-3">
            <Label>Buscar por nombre o documento</Label>
            <Input value={filtro.texto} onChange={(e) => setFiltro({ ...filtro, texto: e.target.value })} placeholder="Ej: Pérez o 123"/>
          </div>
          <div className="md:col-span-2">
            <Label>Tipo</Label>
            <Select value={filtro.tipo} onValueChange={(v) => setFiltro({ ...filtro, tipo: v })}>
              <SelectTrigger><SelectValue placeholder="Todos"/></SelectTrigger>
              <SelectContent>
                <SelectItem value="">Todos</SelectItem>
                <SelectItem value="Fonoaudiología">Fonoaudiología</SelectItem>
                <SelectItem value="Ocupacional">Ocupacional</SelectItem>
              </SelectContent>
            </Select>
          </div>
          <div className="md:col-span-2">
            <Label>Asistencia</Label>
            <Select value={filtro.asistencia} onValueChange={(v) => setFiltro({ ...filtro, asistencia: v })}>
              <SelectTrigger><SelectValue placeholder="Todas"/></SelectTrigger>
              <SelectContent>
                <SelectItem value="">Todas</SelectItem>
                <SelectItem value="Asistió">Asistió</SelectItem>
                <SelectItem value="No asistió">No asistió</SelectItem>
              </SelectContent>
            </Select>
          </div>
          <div className="md:col-span-2">
            <Label>No vino más</Label>
            <Select value={filtro.noVinoMas} onValueChange={(v) => setFiltro({ ...filtro, noVinoMas: v })}>
              <SelectTrigger><SelectValue placeholder="Todas"/></SelectTrigger>
              <SelectContent>
                <SelectItem value="">Todas</SelectItem>
                <SelectItem value="Sí">Sí</SelectItem>
                <SelectItem value="No">No</SelectItem>
              </SelectContent>
            </Select>
          </div>
          <div className="md:col-span-3">
            <Label>Mes (YYYY-MM)</Label>
            <Input type="month" value={filtro.mes} onChange={(e) => setFiltro({ ...filtro, mes: e.target.value })} />
          </div>
        </div>
      </div>

      {/* Tabla */}
      <div className="mt-4 overflow-x-auto">
        <table className="min-w-full text-sm">
          <thead>
            <tr className="bg-gray-50">
              {[
                "ID","Paciente","Documento","Tipo","Fecha","Asistencia","Doble","No vino más","Usuario","Observaciones","Acciones"
              ].map((h) => (
                <th key={h} className="text-left px-3 py-2 font-medium text-gray-700">{h}</th>
              ))}
            </tr>
          </thead>
          <tbody>
            {sesionesFiltradas.map((s) => (
              <tr key={s.id} className="border-b">
                <td className="px-3 py-2">{s.id}</td>
                <td className="px-3 py-2">{s.nombre}</td>
                <td className="px-3 py-2">{s.documento}</td>
                <td className="px-3 py-2">{s.tipo}</td>
                <td className="px-3 py-2">{s.fecha}</td>
                <td className={`px-3 py-2 ${s.asistencia === 'No asistió' ? 'text-red-700 font-medium' : ''}`}>{s.asistencia}</td>
                <td className="px-3 py-2">{s.doble}</td>
                <td className="px-3 py-2">{s.noVinoMas}</td>
                <td className="px-3 py-2">{s.usuario}</td>
                <td className="px-3 py-2 max-w-[320px] truncate" title={s.observaciones}>{s.observaciones}</td>
                <td className="px-3 py-2">
                  <Button variant="ghost" size="sm" onClick={() => removeSesion(s.id)}><Trash2 className="w-4 h-4"/></Button>
                </td>
              </tr>
            ))}
            {sesionesFiltradas.length === 0 && (
              <tr><td className="px-3 py-8 text-center text-gray-500" colSpan={11}>No hay registros con los filtros actuales</td></tr>
            )}
          </tbody>
        </table>
      </div>
    </Section>
  );
}

// --- App principal ---
export default function App() {
  const [currentUser, setCurrentUser] = useState(loadLS(LS_KEYS.activo, null));

  useEffect(() => {
    // Inicializa usuarios por primera vez si no existen
    const existing = loadLS(LS_KEYS.usuarios, null);
    if (!existing) saveLS(LS_KEYS.usuarios, defaultUsers);
  }, []);

  if (!currentUser) {
    return <Login onLogin={setCurrentUser} />;
  }

  const logout = () => { localStorage.removeItem(LS_KEYS.activo); setCurrentUser(null); };

  return (
    <div className="min-h-screen bg-white">
      {/* Header */}
      <div className="sticky top-0 z-10 backdrop-blur bg-white/80 border-b">
        <div className="max-w-6xl mx-auto px-4 py-3 flex items-center justify-between">
          <div className="flex items-center gap-3">
            <div className="w-9 h-9 rounded-2xl bg-indigo-600 text-white grid place-items-center font-bold">CT</div>
            <div>
              <p className="font-semibold leading-tight">Control de Sesiones</p>
              <p className="text-xs text-gray-500">Fonoaudiología y Terapia Ocupacional</p>
            </div>
          </div>
          <div className="flex items-center gap-3">
            <Badge className={currentUser.rol === 'Administrador' ? 'bg-indigo-50 text-indigo-700' : ''}>
              <Shield className="w-3 h-3 mr-1"/>{currentUser.rol}
            </Badge>
            <span className="text-sm">{currentUser.usuario}</span>
            <Button variant="outline" size="sm" onClick={logout}><LogOut className="w-4 h-4 mr-1"/>Salir</Button>
          </div>
        </div>
      </div>

      {/* Contenido */}
      <div className="max-w-6xl mx-auto p-4 grid gap-4">
        <Usuarios currentUser={currentUser} />
        <Pacientes />
        <RegistroSesiones currentUser={currentUser} />
      </div>
    </div>
  );
}
