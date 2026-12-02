local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local HttpService = game:GetService("HttpService")
local VirtualInputManager = game:GetService("VirtualInputManager")
local packets = require(ReplicatedStorage.Modules.util.packets)
local player = Players.LocalPlayer
local pgui = player:WaitForChild("PlayerGui")
if _G.BoogaHubTemizle then
_G.BoogaHubTemizle()
end
local TEMA = {
bg = Color3.fromRGB(10, 10, 12),
ustBar = Color3.fromRGB(16, 16, 19),
eleman = Color3.fromRGB(22, 22, 26),
elemanAktif = Color3.fromRGB(38, 38, 46),
kenar = Color3.fromRGB(40, 40, 48),
acik = Color3.fromRGB(32, 130, 68),
kapali = Color3.fromRGB(130, 36, 36),
vurgu = Color3.fromRGB(48, 82, 145),
yazi = Color3.fromRGB(230, 230, 235),
altYazi = Color3.fromRGB(175, 175, 185)
}
local scriptCalisiyor = true
local ekHooks, ekTemizle = {}, {}
local CONFIG_KLASOR = "BoogaHub_Configs"
local AUTOLOAD_DOSYA = CONFIG_KLASOR .. "/_autoload.txt"
local dosyaDestegi = (writefile and readfile and isfolder and makefolder and listfiles and isfile) ~= nil
if dosyaDestegi and not isfolder(CONFIG_KLASOR) then
makefolder(CONFIG_KLASOR)
end
local ayarlar = {
guiTusu = Enum.KeyCode.RightShift,
eatAktif = false,
canEsigi = 99,
hungerAktif = false,
hungerEsigi = 50,
cps = 30,
itemAdi = "Bloodfruit",
eatTusu = Enum.KeyCode.F,
pickupAktif = false,
pickupMesafe = 30,
pickupGecikme = 0.2,
yavasMod = false,
tumunuAl = false,
espMaden = false,
espGod = false,
espBoss = false,
espOyuncu = false,
pathAktif = false,
pathBekleme = 5,
autoClickAktif = false,
fpsGolge = false, fpsMateryal = false, fpsEfekt = false, fpsSis = false, fpsKalite = false,
killauraAktif = false, killauraNPC = true, killauraPlayer = false, killauraMenzil = 25, killauraCps = 16,
autoPitch = false, pitchDuvarTuru = "Auto", pitchMod = "Dip Dibe (Hizli)", pitchBosluk = 2.2, pitchAralik = 0.34, pitchOngoru = 0.05,
pitchMenzil = 16, pitchInsanGibi = false, pitchSikistiriciKill = true, pitchTusu = Enum.KeyCode.G, tribeKontrol = true,
marketSniper = false, marketOtoAl = false, marketEsik = 50, marketTaramaAralik = 8,
marketMaxFiyat = 100000, marketMaxAdet = 1, marketListingType = 1, marketTakipListesi = {},
marketSafeMod = true, marketFullTarama = false, marketFullMaxItem = 50,
eventEsp = false, eventYuru = false, eventMenzil = 800, boltTusu = Enum.KeyCode.Z, boltMenzil = 80, boltAralik = 0.2, yayAim = false, yayMenzil = 150,
ciftlikEkim = false, ciftlikHasat = false, ciftlikKos = false, tohumAdi = "Bloodfruit", ciftlikMenzil = 7, hasatMenzil = 10, kosMenzil = 500
}
local guncelAclik = 100
local aclikDinleniyor = false
local function aclikDinleBaslat()
if aclikDinleniyor then return end
aclikDinleniyor = true
task.spawn(function()
local gu
pcall(function() gu = require(ReplicatedStorage.Modules.util.gameUtil) end)
while scriptCalisiyor do
pcall(function()
local f = gu and gu.Data and gu.Data.stats and gu.Data.stats.food
if f then guncelAclik = f end
end)
task.wait(0.25)
end
end)
end
table.insert(ekHooks, function() if ayarlar.hungerAktif then aclikDinleBaslat() end end)
local itemListesi = {
{ ad = "Raw Gold", secili = true }, { ad = "Gold", secili = true },
{ ad = "Crystal Chunk", secili = true }, { ad = "Coin", secili = true },
{ ad = "Essence", secili = true }, { ad = "Raw Magnetite", secili = true },
{ ad = "Magnetite", secili = true }, { ad = "Raw Adurite", secili = true },
{ ad = "Adurite", secili = true }, { ad = "Emerald", secili = true },
{ ad = "Pink Diamond", secili = true }, { ad = "Void Shard", secili = true },
{ ad = "Obsidian", secili = true }, { ad = "Spirit Key", secili = true },
{ ad = "Bloodfruit", secili = true }, { ad = "Raw Iron", secili = false },
{ ad = "Iron", secili = false }, { ad = "Coal", secili = false },
{ ad = "Stone", secili = false }, { ad = "Log", secili = false },
{ ad = "Wood", secili = false }, { ad = "Leaves", secili = false },
{ ad = "Raw Meat", secili = false }, { ad = "Cooked Meat", secili = false },
{ ad = "Raw Fish", secili = false }, { ad = "Cooked Fish", secili = false },
{ ad = "Berry", secili = false }, { ad = "Apple", secili = false },
{ ad = "Hide", secili = false }, { ad = "Ice Cube", secili = false }
}
local seciliItemler = {}
local itemButonlari = {}
for _, v in ipairs(itemListesi) do
seciliItemler[v.ad:lower()] = v.secili
end
local pathNoktalari = {}
local tusBasili = false
local tusBekleniyor = false
local aktifESP = {}
local uiSenkron = {}
local madenAnahtarlar = { "gold", "crystal", "magnetite", "adurite", "emerald", "pink diamond", "void", "iron", "coal", "spirit", "obsidian", "meteor", "node", "ore" }
local godAnahtarlar = { "god", "old god", "ancient", "miser", "totem" }
local bossAnahtarlar = { "boss", "knight", "horseman", "greybeard", "queen", "shelly", "golem", "giant", "servant", "king" }
local function isimEslesirMi(isim, liste)
local kucuk = isim:lower()
for _, kelime in ipairs(liste) do
if kucuk:find(kelime, 1, true) then return true end
end
return false
end
local function slotBul(itemAdi)
local mainGui = pgui:FindFirstChild("MainGui")
local rightPanel = mainGui and mainGui:FindFirstChild("RightPanel")
local inv = rightPanel and rightPanel:FindFirstChild("Inventory")
local list = inv and inv:FindFirstChild("List")
if not list then return nil end
local item = list:FindFirstChild(itemAdi)
if item and item:IsA("GuiObject") then return item.LayoutOrder end
return nil
end
local function suruklenebilirYap(hedef, tutamac)
tutamac = tutamac or hedef
local surukleniyor, baslangicPos, baslangicInput
tutamac.InputBegan:Connect(function(input)
if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
surukleniyor = true
baslangicInput = input.Position
baslangicPos = hedef.Position
input.Changed:Connect(function()
if input.UserInputState == Enum.UserInputState.End then surukleniyor = false end
end)
end
end)
UserInputService.InputChanged:Connect(function(input)
if surukleniyor and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
local delta = input.Position - baslangicInput
hedef.Position = UDim2.new(baslangicPos.X.Scale, baslangicPos.X.Offset + delta.X, baslangicPos.Y.Scale, baslangicPos.Y.Offset + delta.Y)
end
end)
end
local markerKlasor = workspace:FindFirstChild("BoogaHub_PathMarkers")
if markerKlasor then markerKlasor:Destroy() end
markerKlasor = Instance.new("Folder")
markerKlasor.Name = "BoogaHub_PathMarkers"
markerKlasor.Parent = workspace
local function markerlariYenile()
markerKlasor:ClearAllChildren()
for i, p in ipairs(pathNoktalari) do
local daire = Instance.new("Part")
daire.Name = "Point_" .. i
daire.Shape = Enum.PartType.Cylinder
daire.Size = Vector3.new(0.25, 3.5, 3.5)
daire.CFrame = CFrame.new(p.x, p.y - 2.6, p.z) * CFrame.Angles(0, 0, math.rad(90))
daire.Anchored = true
daire.CanCollide = false
daire.Material = Enum.Material.Neon
daire.Color = Color3.fromRGB(70, 175, 255)
daire.Transparency = 0.35
daire.Parent = markerKlasor
local bb = Instance.new("BillboardGui", daire)
bb.Size = UDim2.new(0, 50, 0, 24)
bb.StudsOffset = Vector3.new(0, 2, 0)
bb.AlwaysOnTop = true
local lbl = Instance.new("TextLabel", bb)
lbl.Size = UDim2.new(1, 0, 1, 0)
lbl.BackgroundTransparency = 1
lbl.Text = "#" .. i
lbl.TextColor3 = Color3.new(1, 1, 1)
lbl.TextStrokeTransparency = 0.2
lbl.Font = Enum.Font.Code
lbl.TextSize = 14
end
end
local tribeRenkTablo
pcall(function() tribeRenkTablo = require(ReplicatedStorage.Modules.data.colorData).TribeColors end)
local function tribeRenkCoz(str)
if type(str) ~= "string" or str == "" then return Color3.fromRGB(255, 170, 60) end
if tribeRenkTablo and tribeRenkTablo[str] then return tribeRenkTablo[str] end
local ok, c = pcall(function()
if str:match("^#?%x%x%x%x%x%x$") then return Color3.fromHex(str) end
local r, g, b = str:match("(%d+%.?%d*)[,%s]+(%d+%.?%d*)[,%s]+(%d+%.?%d*)")
if r then
r, g, b = tonumber(r), tonumber(g), tonumber(b)
if r <= 1 and g <= 1 and b <= 1 then return Color3.new(r, g, b) end
return Color3.fromRGB(r, g, b)
end
return BrickColor.new(str).Color
end)
return ok and c or Color3.fromRGB(255, 170, 60)
end
local tribeUyesiDis, tribeDinleDis, tribeDurumDis
local function espTemizleHepsi()
for _, veri in pairs(aktifESP) do
if veri.gui and veri.gui.Parent then veri.gui:Destroy() end
end
table.clear(aktifESP)
end
local function espEkle(obj, baslik, renk)
if aktifESP[obj] then return end
local adornee = obj:IsA("BasePart") and obj or (obj:IsA("Model") and (obj:FindFirstChild("HumanoidRootPart") or obj.PrimaryPart or obj:FindFirstChildWhichIsA("BasePart")))
if not adornee then return end
local bb = Instance.new("BillboardGui")
bb.Name = "BoogaESP"
bb.Adornee = adornee
bb.Size = UDim2.new(0, 130, 0, 16)
bb.MaxDistance = 2500
bb.StudsOffset = Vector3.new(0, 3.5, 0)
bb.AlwaysOnTop = true
bb.Parent = adornee
local lbl = Instance.new("TextLabel", bb)
lbl.Name = "Etiket"
lbl.Size = UDim2.new(1, 0, 1, 0)
lbl.BackgroundTransparency = 1
lbl.Text = baslik
lbl.TextColor3 = renk
lbl.TextStrokeTransparency = 0.75
lbl.Font = Enum.Font.GothamMedium
lbl.TextSize = 11
aktifESP[obj] = { gui = bb, part = adornee, ad = baslik }
end
local function espGuncelle()
for obj, veri in pairs(aktifESP) do
if not obj.Parent or not veri.gui.Parent then
if veri.gui then veri.gui:Destroy() end
aktifESP[obj] = nil
end
end
if not (ayarlar.espMaden or ayarlar.espGod or ayarlar.espBoss or ayarlar.espOyuncu) then
espTemizleHepsi()
return
end
local resources = workspace:FindFirstChild("Resources")
if resources then
for _, v in ipairs(resources:GetChildren()) do
if ayarlar.espGod and isimEslesirMi(v.Name, godAnahtarlar) then
espEkle(v, "[GOD] " .. v.Name, Color3.fromRGB(255, 215, 0))
elseif ayarlar.espMaden and isimEslesirMi(v.Name, madenAnahtarlar) then
espEkle(v, "[MADEN] " .. v.Name, Color3.fromRGB(80, 220, 255))
end
end
end
if ayarlar.espBoss then
for _, klasorAdi in ipairs({"Critters", "HumanoidCritters"}) do
local klasor = workspace:FindFirstChild(klasorAdi)
if klasor then
for _, v in ipairs(klasor:GetChildren()) do
if isimEslesirMi(v.Name, bossAnahtarlar) then
espEkle(v, "[BOSS] " .. v.Name, Color3.fromRGB(255, 65, 65))
end
end
end
end
end
if ayarlar.espOyuncu then
local pf = workspace:FindFirstChild("Players")
if pf then
for _, v in ipairs(pf:GetChildren()) do
if v ~= player.Character then
local durum, trRenk = nil, nil
if tribeDurumDis then local ok, d, r = pcall(tribeDurumDis, v); if ok then durum, trRenk = d, r end end
local baslik, renk
if durum == "own" then
baslik = "[TRIBE] " .. v.Name; renk = Color3.fromRGB(90, 255, 120)
elseif durum == "ally" then
baslik = "[ALLY] " .. v.Name; renk = Color3.fromRGB(80, 220, 255)
elseif durum == "other" then
baslik = "[" .. tostring(trRenk) .. "] " .. v.Name; renk = tribeRenkCoz(trRenk)
else
baslik = "[PLR] " .. v.Name; renk = Color3.fromRGB(255, 70, 70)
end
local mevcut = aktifESP[v]
if mevcut then
mevcut.ad = baslik
local e = mevcut.gui and mevcut.gui:FindFirstChild("Etiket")
if e then e.TextColor3 = renk end
else
espEkle(v, baslik, renk)
end
end
end
end
end
end
local parentGui = (gethui and gethui()) or game:GetService("CoreGui")
if parentGui:FindFirstChild("BoogaHubPanel") then
parentGui.BoogaHubPanel:Destroy()
end
local sg = Instance.new("ScreenGui")
sg.Name = "BoogaHubPanel"
sg.ResetOnSpawn = false
sg.Parent = parentGui
local bildir
do
local TweenService = game:GetService("TweenService")
local aktif = {}
local function duzenle()
for i, b in ipairs(aktif) do
TweenService:Create(b, TweenInfo.new(0.2), { Position = UDim2.new(0.5, -180, 0, 50 + (i - 1) * 36) }):Play()
end
end
bildir = function(metin, tur)
local renk = (tur == "basari" and Color3.fromRGB(80, 210, 130)) or (tur == "hata" and Color3.fromRGB(220, 70, 70)) or Color3.fromRGB(90, 140, 240)
local n = Instance.new("TextLabel", sg)
n.Size = UDim2.new(0, 360, 0, 30); n.Position = UDim2.new(0.5, -180, 0, 50 + #aktif * 36)
n.BackgroundColor3 = TEMA.ustBar; n.Text = "  " .. metin; n.TextColor3 = renk
n.TextXAlignment = Enum.TextXAlignment.Left; n.Font = Enum.Font.Code; n.TextSize = 12; n.ZIndex = 100
Instance.new("UICorner", n).CornerRadius = UDim.new(0, 6)
local st = Instance.new("UIStroke", n); st.Color = renk; st.Thickness = 1
table.insert(aktif, n)
task.spawn(function()
task.wait(2.5)
for i, b in ipairs(aktif) do if b == n then table.remove(aktif, i); break end end
duzenle()
n:Destroy()
end)
end
end
local acKapaBtn = Instance.new("TextButton", sg)
acKapaBtn.Size = UDim2.new(0, 38, 0, 38)
acKapaBtn.Position = UDim2.new(0, 14, 0.5, -19)
acKapaBtn.BackgroundColor3 = TEMA.bg
acKapaBtn.Text = "BH"
acKapaBtn.TextColor3 = TEMA.yazi
acKapaBtn.Font = Enum.Font.Code
acKapaBtn.TextSize = 14
Instance.new("UICorner", acKapaBtn).CornerRadius = UDim.new(0, 8)
local btnStroke = Instance.new("UIStroke", acKapaBtn)
btnStroke.Color = TEMA.kenar
btnStroke.Thickness = 1.5
suruklenebilirYap(acKapaBtn)
local frame = Instance.new("Frame", sg)
frame.Size = UDim2.new(0, 500, 0, 260)
frame.Position = UDim2.new(0.5, -250, 0.2, 0)
frame.BackgroundColor3 = TEMA.bg
frame.BorderSizePixel = 0
frame.ClipsDescendants = true
Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 8)
local stroke = Instance.new("UIStroke", frame)
stroke.Color = TEMA.kenar
stroke.Thickness = 1
local title = Instance.new("TextLabel", frame)
title.Size = UDim2.new(1, 0, 0, 28)
title.BackgroundColor3 = TEMA.ustBar
title.Text = "  BOOGA HUB  |  MAT BLACK [RShift]"
title.TextColor3 = TEMA.yazi
title.Font = Enum.Font.Code
title.TextSize = 12
title.TextXAlignment = Enum.TextXAlignment.Left
Instance.new("UICorner", title).CornerRadius = UDim.new(0, 8)
suruklenebilirYap(frame, title)
local gizleBtn = Instance.new("TextButton", title)
gizleBtn.Size = UDim2.new(0, 24, 0, 20)
gizleBtn.Position = UDim2.new(1, -28, 0, 4)
gizleBtn.BackgroundColor3 = TEMA.eleman
gizleBtn.Text = "-"
gizleBtn.TextColor3 = TEMA.yazi
gizleBtn.Font = Enum.Font.Code
gizleBtn.TextSize = 14
Instance.new("UICorner", gizleBtn).CornerRadius = UDim.new(0, 4)
local filterFrame = Instance.new("Frame", sg)
filterFrame.Size = UDim2.new(0, 340, 0, 215)
filterFrame.Position = UDim2.new(0.5, -170, 0.58, 0)
filterFrame.BackgroundColor3 = TEMA.bg
filterFrame.BorderSizePixel = 0
filterFrame.Visible = false
Instance.new("UICorner", filterFrame).CornerRadius = UDim.new(0, 8)
local fStroke = Instance.new("UIStroke", filterFrame)
fStroke.Color = TEMA.kenar
fStroke.Thickness = 1
local fTitle = Instance.new("TextLabel", filterFrame)
fTitle.Size = UDim2.new(1, 0, 0, 28)
fTitle.BackgroundColor3 = TEMA.ustBar
fTitle.Text = "  TOPLANACAK ITEMLER"
fTitle.TextColor3 = TEMA.yazi
fTitle.Font = Enum.Font.Code
fTitle.TextSize = 12
fTitle.TextXAlignment = Enum.TextXAlignment.Left
Instance.new("UICorner", fTitle).CornerRadius = UDim.new(0, 8)
suruklenebilirYap(filterFrame, fTitle)
local fKapat = Instance.new("TextButton", fTitle)
fKapat.Size = UDim2.new(0, 24, 0, 20)
fKapat.Position = UDim2.new(1, -28, 0, 4)
fKapat.BackgroundColor3 = TEMA.kapali
fKapat.Text = "X"
fKapat.TextColor3 = Color3.new(1, 1, 1)
fKapat.Font = Enum.Font.Code
fKapat.TextSize = 12
Instance.new("UICorner", fKapat).CornerRadius = UDim.new(0, 4)
fKapat.MouseButton1Click:Connect(function() filterFrame.Visible = false end)
local scroll = Instance.new("ScrollingFrame", filterFrame)
scroll.Size = UDim2.new(1, -12, 1, -38)
scroll.Position = UDim2.new(0, 6, 0, 32)
scroll.BackgroundTransparency = 1
scroll.ScrollBarThickness = 4
scroll.CanvasSize = UDim2.new(0, 0, 0, 0)
scroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
local grid = Instance.new("UIGridLayout", scroll)
grid.CellSize = UDim2.new(0.315, 0, 0, 24)
grid.CellPadding = UDim2.new(0.025, 0, 0, 5)
grid.SortOrder = Enum.SortOrder.LayoutOrder
for i, veri in ipairs(itemListesi) do
local b = Instance.new("TextButton", scroll)
b.LayoutOrder = i
b.Text = veri.ad
b.TextColor3 = TEMA.yazi
b.Font = Enum.Font.Code
b.TextSize = 11
b.TextTruncate = Enum.TextTruncate.AtEnd
b.BackgroundColor3 = veri.secili and TEMA.acik or TEMA.eleman
Instance.new("UICorner", b).CornerRadius = UDim.new(0, 5)
local key = veri.ad:lower()
itemButonlari[key] = b
b.MouseButton1Click:Connect(function()
seciliItemler[key] = not seciliItemler[key]
b.BackgroundColor3 = seciliItemler[key] and TEMA.acik or TEMA.eleman
end)
end
local function guiDegistir()
frame.Visible = not frame.Visible
if not frame.Visible then filterFrame.Visible = false end
end
acKapaBtn.MouseButton1Click:Connect(guiDegistir)
gizleBtn.MouseButton1Click:Connect(guiDegistir)
local tabBar = Instance.new("ScrollingFrame", frame)
tabBar.Size = UDim2.new(0, 84, 1, -38)
tabBar.Position = UDim2.new(0, 6, 0, 32)
tabBar.BackgroundTransparency = 1
tabBar.BorderSizePixel = 0
tabBar.ScrollBarThickness = 3
tabBar.CanvasSize = UDim2.new(0, 0, 0, 0)
tabBar.AutomaticCanvasSize = Enum.AutomaticSize.Y
tabBar.ScrollingDirection = Enum.ScrollingDirection.Y
local tabLayout = Instance.new("UIListLayout", tabBar)
tabLayout.Padding = UDim.new(0, 4)
tabLayout.SortOrder = Enum.SortOrder.LayoutOrder
local pages, tabButtons = {}, {}
local function sekmeSec(secilen)
for ad, page in pairs(pages) do
page.Visible = (ad == secilen)
tabButtons[ad].BackgroundColor3 = (ad == secilen) and TEMA.elemanAktif or TEMA.eleman
tabButtons[ad].TextColor3 = (ad == secilen) and Color3.new(1, 1, 1) or TEMA.altYazi
end
end
local sekmeAdlari = {"Eat", "Pickup", "Visuals", "Combat", "Path", "Event", "Farm", "Market", "Ayarlar", "Config"}
for i, ad in ipairs(sekmeAdlari) do
local btn = Instance.new("TextButton", tabBar)
btn.Size = UDim2.new(1, -6, 0, 28)
btn.LayoutOrder = i
btn.BackgroundColor3 = TEMA.eleman
btn.Text = ad:upper()
btn.TextColor3 = TEMA.altYazi
btn.Font = Enum.Font.Code
btn.TextSize = 11
Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 5)
local tStroke = Instance.new("UIStroke", btn)
tStroke.Color = TEMA.kenar
tStroke.Thickness = 1
tabButtons[ad] = btn
local page = Instance.new("ScrollingFrame", frame)
page.Size = UDim2.new(1, -100, 1, -40)
page.Position = UDim2.new(0, 94, 0, 34)
page.BackgroundTransparency = 1
page.BorderSizePixel = 0
page.ScrollBarThickness = 3
page.CanvasSize = UDim2.new(0, 0, 0, 0)
page.AutomaticCanvasSize = Enum.AutomaticSize.Y
page.Visible = false
pages[ad] = page
btn.MouseButton1Click:Connect(function() sekmeSec(ad) end)
end
local function toggleEkle(parent, sutun, yPos, metin, ayarAnahtar, onDegis)
local xPos = (sutun == 1) and 0 or 0.51
local genislik = (sutun == 0) and 1 or 0.49
local btn = Instance.new("TextButton", parent)
btn.Size = UDim2.new(genislik, 0, 0, 26)
btn.Position = UDim2.new(xPos, 0, 0, yPos)
btn.TextColor3 = Color3.new(1, 1, 1)
btn.Font = Enum.Font.Code
btn.TextSize = 11
Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 5)
local function guncelle()
local durum = ayarlar[ayarAnahtar]
btn.Text = metin .. (durum and ": ACIK" or ": KAPALI")
btn.BackgroundColor3 = durum and TEMA.acik or TEMA.kapali
end
guncelle()
table.insert(uiSenkron, guncelle)
btn.MouseButton1Click:Connect(function()
ayarlar[ayarAnahtar] = not ayarlar[ayarAnahtar]
guncelle()
if onDegis then onDegis(ayarlar[ayarAnahtar]) end
end)
return btn
end
local function inputEkle(parent, sutun, yPos, etiket, ayarAnahtar, metinMi, minV, maxV)
local xPos = (sutun == 1) and 0 or 0.51
local genislik = (sutun == 0) and 1 or 0.49
local holder = Instance.new("Frame", parent)
holder.Size = UDim2.new(genislik, 0, 0, 26)
holder.Position = UDim2.new(xPos, 0, 0, yPos)
holder.BackgroundColor3 = TEMA.ustBar
Instance.new("UICorner", holder).CornerRadius = UDim.new(0, 5)
local lbl = Instance.new("TextLabel", holder)
lbl.Size = UDim2.new(0.56, 0, 1, 0)
lbl.Position = UDim2.new(0, 6, 0, 0)
lbl.BackgroundTransparency = 1
lbl.Text = etiket
lbl.TextColor3 = TEMA.altYazi
lbl.Font = Enum.Font.Code
lbl.TextSize = 11
lbl.TextXAlignment = Enum.TextXAlignment.Left
local box = Instance.new("TextBox", holder)
box.Size = UDim2.new(0.40, 0, 0, 20)
box.Position = UDim2.new(0.58, 0, 0, 3)
box.BackgroundColor3 = TEMA.eleman
box.TextColor3 = TEMA.yazi
box.Font = Enum.Font.Code
box.TextSize = 11
box.ClearTextOnFocus = false
Instance.new("UICorner", box).CornerRadius = UDim.new(0, 4)
local function guncelle()
box.Text = tostring(ayarlar[ayarAnahtar])
end
guncelle()
table.insert(uiSenkron, guncelle)
box.FocusLost:Connect(function()
if metinMi then
if box.Text ~= "" then ayarlar[ayarAnahtar] = box.Text else guncelle() end
else
local sayi = tonumber(box.Text)
if sayi then
if minV and maxV then sayi = math.clamp(sayi, minV, maxV)
elseif minV then sayi = math.max(minV, sayi) end
ayarlar[ayarAnahtar] = sayi
end
guncelle()
end
end)
end
toggleEkle(pages.Eat, 1, 2, "AUTO-EAT", "eatAktif")
inputEkle(pages.Eat, 1, 34, "Can Esigi %:", "canEsigi", false, 1, 99)
toggleEkle(pages.Eat, 1, 66, "AUTO-HUNGER", "hungerAktif", function(v) if v then aclikDinleBaslat() end end)
inputEkle(pages.Eat, 1, 98, "Aclik Esigi %:", "hungerEsigi", false, 1, 99)
inputEkle(pages.Eat, 2, 2, "Hiz (CPS):", "cps", false, 1, nil)
inputEkle(pages.Eat, 2, 34, "Esya Adi:", "itemAdi", true)
local keyHolder = Instance.new("Frame", pages.Eat)
keyHolder.Size = UDim2.new(0.49, 0, 0, 26)
keyHolder.Position = UDim2.new(0.51, 0, 0, 66)
keyHolder.BackgroundColor3 = TEMA.ustBar
Instance.new("UICorner", keyHolder).CornerRadius = UDim.new(0, 5)
local keyLbl = Instance.new("TextLabel", keyHolder)
keyLbl.Size = UDim2.new(0.56, 0, 1, 0)
keyLbl.Position = UDim2.new(0, 6, 0, 0)
keyLbl.BackgroundTransparency = 1
keyLbl.Text = "Seri Tus:"
keyLbl.TextColor3 = TEMA.altYazi
keyLbl.Font = Enum.Font.Code
keyLbl.TextSize = 11
keyLbl.TextXAlignment = Enum.TextXAlignment.Left
local keyBtn = Instance.new("TextButton", keyHolder)
keyBtn.Size = UDim2.new(0.40, 0, 0, 20)
keyBtn.Position = UDim2.new(0.58, 0, 0, 3)
keyBtn.BackgroundColor3 = TEMA.vurgu
keyBtn.Text = ayarlar.eatTusu.Name
keyBtn.TextColor3 = Color3.new(1, 1, 1)
keyBtn.Font = Enum.Font.Code
keyBtn.TextSize = 11
Instance.new("UICorner", keyBtn).CornerRadius = UDim.new(0, 4)
table.insert(uiSenkron, function() keyBtn.Text = ayarlar.eatTusu.Name end)
keyBtn.MouseButton1Click:Connect(function()
tusBekleniyor = true
keyBtn.Text = "BAS..."
keyBtn.BackgroundColor3 = Color3.fromRGB(185, 125, 30)
end)
toggleEkle(pages.Pickup, 1, 4, "AUTO-PICKUP", "pickupAktif")
toggleEkle(pages.Pickup, 1, 38, "YAVAS MOD", "yavasMod")
toggleEkle(pages.Pickup, 1, 72, "TUMUNU AL", "tumunuAl")
inputEkle(pages.Pickup, 2, 4, "Mesafe (Stud):", "pickupMesafe", false, 5, 100)
inputEkle(pages.Pickup, 2, 38, "Gecikme (sn):", "pickupGecikme", false, 0.05, 5)
local filtreAcBtn = Instance.new("TextButton", pages.Pickup)
filtreAcBtn.Size = UDim2.new(0.49, 0, 0, 26)
filtreAcBtn.Position = UDim2.new(0.51, 0, 0, 72)
filtreAcBtn.BackgroundColor3 = TEMA.vurgu
filtreAcBtn.Text = "ITEM FILTRESI"
filtreAcBtn.TextColor3 = Color3.new(1, 1, 1)
filtreAcBtn.Font = Enum.Font.Code
filtreAcBtn.TextSize = 11
Instance.new("UICorner", filtreAcBtn).CornerRadius = UDim.new(0, 5)
filtreAcBtn.MouseButton1Click:Connect(function() filterFrame.Visible = not filterFrame.Visible end)
toggleEkle(pages.Visuals, 1, 12, "MADEN ESP", "espMaden", function() espTemizleHepsi(); espGuncelle() end)
toggleEkle(pages.Visuals, 2, 12, "GOD ESP", "espGod", function() espTemizleHepsi(); espGuncelle() end)
toggleEkle(pages.Visuals, 1, 48, "BOSS ESP", "espBoss", function() espTemizleHepsi(); espGuncelle() end)
toggleEkle(pages.Visuals, 2, 48, "PLAYER ESP", "espOyuncu", function(v) if v and tribeDinleDis then tribeDinleDis() end espTemizleHepsi(); espGuncelle() end)
local pathBilgi = Instance.new("TextLabel", pages.Path)
pathBilgi.Size = UDim2.new(0.49, 0, 0, 22)
pathBilgi.Position = UDim2.new(0, 0, 0, 2)
pathBilgi.BackgroundColor3 = TEMA.ustBar
pathBilgi.Text = "Kayitli Konum: 0"
pathBilgi.TextColor3 = Color3.fromRGB(130, 195, 255)
pathBilgi.Font = Enum.Font.Code
pathBilgi.TextSize = 11
Instance.new("UICorner", pathBilgi).CornerRadius = UDim.new(0, 5)
local function pathBilgiGuncelle() pathBilgi.Text = "Kayitli Konum: " .. #pathNoktalari end
table.insert(uiSenkron, pathBilgiGuncelle)
local savePointBtn = Instance.new("TextButton", pages.Path)
savePointBtn.Size = UDim2.new(0.30, 0, 0, 26)
savePointBtn.Position = UDim2.new(0, 0, 0, 30)
savePointBtn.BackgroundColor3 = TEMA.vurgu
savePointBtn.Text = "+ KONUM KAYDET"
savePointBtn.TextColor3 = Color3.new(1, 1, 1)
savePointBtn.Font = Enum.Font.Code
savePointBtn.TextSize = 11
Instance.new("UICorner", savePointBtn).CornerRadius = UDim.new(0, 5)
local clearPointBtn = Instance.new("TextButton", pages.Path)
clearPointBtn.Size = UDim2.new(0.17, 0, 0, 26)
clearPointBtn.Position = UDim2.new(0.32, 0, 0, 30)
clearPointBtn.BackgroundColor3 = TEMA.kapali
clearPointBtn.Text = "TEMIZLE"
clearPointBtn.TextColor3 = Color3.new(1, 1, 1)
clearPointBtn.Font = Enum.Font.Code
clearPointBtn.TextSize = 10
Instance.new("UICorner", clearPointBtn).CornerRadius = UDim.new(0, 5)
savePointBtn.MouseButton1Click:Connect(function()
local hrp = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
if hrp then
table.insert(pathNoktalari, { x = hrp.Position.X, y = hrp.Position.Y, z = hrp.Position.Z })
markerlariYenile()
pathBilgiGuncelle()
end
end)
clearPointBtn.MouseButton1Click:Connect(function()
ayarlar.pathAktif = false
table.clear(pathNoktalari)
markerlariYenile()
for _, fn in ipairs(uiSenkron) do fn() end
end)
inputEkle(pages.Path, 1, 64, "Bekleme (sn):", "pathBekleme", false, 0, 300)
toggleEkle(pages.Path, 2, 2, "PATH YURU (LOOP)", "pathAktif")
toggleEkle(pages.Path, 2, 36, "AUTO-CLICKER", "autoClickAktif")
do
local tribeUyeleri = {}
local tribeRenk = {}
local benimRenk = nil
local muttefikRenk = {}
local muttefikUye = {}
local tribeDinleniyor = false
local function tribeYenile()
local gu = require(ReplicatedStorage.Modules.util.gameUtil)
local tr = gu.tribes
if type(tr) ~= "table" then return end
table.clear(tribeUyeleri); table.clear(tribeRenk); table.clear(muttefikUye)
for renk, t in pairs(tr) do
for _, m in pairs(t.members or {}) do
if m.userId then tribeRenk[m.userId] = renk end
end
end
benimRenk = gu.isInATribe(player.UserId)
if benimRenk then
for uid, renk in pairs(tribeRenk) do
if renk == benimRenk then tribeUyeleri[uid] = true
elseif gu.areTribesAllies(benimRenk, renk) then muttefikUye[uid] = true end
end
end
end
local function tribeDinleBaslat()
if tribeDinleniyor then return end
tribeDinleniyor = true
task.spawn(function()
while scriptCalisiyor do
pcall(tribeYenile)
task.wait(1)
end
end)
end
tribeDinleDis = tribeDinleBaslat
local function entityUserIdAl(ent)
local uid = ent:GetAttribute("UserId") or ent:GetAttribute("userId") or ent:GetAttribute("Owner")
if uid then return uid end
local plr = Players:GetPlayerFromCharacter(ent); if plr then return plr.UserId end
for _, d in ipairs(ent:GetDescendants()) do local did = d:GetAttribute("UserId") or d:GetAttribute("userId"); if did then return did end end
return nil
end
local function tribeUyesiMi(ent)
if not ayarlar.tribeKontrol then return false end
if ent == player.Character then return true end
local uid = entityUserIdAl(ent)
return (uid ~= nil) and (uid == player.UserId or tribeUyeleri[uid] == true or muttefikUye[uid] == true)
end
tribeUyesiDis = tribeUyesiMi
tribeDurumDis = function(ent)
local uid = entityUserIdAl(ent)
if not uid then return nil, nil end
if uid == player.UserId or tribeUyeleri[uid] then return "own", tribeRenk[uid] or benimRenk end
if muttefikUye[uid] then return "ally", tribeRenk[uid] end
if tribeRenk[uid] then return "other", tribeRenk[uid] end
return nil, nil
end
local function envList()
local mg = pgui:FindFirstChild("MainGui"); local rp = mg and mg:FindFirstChild("RightPanel")
local inv = rp and rp:FindFirstChild("Inventory"); return inv and inv:FindFirstChild("List")
end
local function guiMiktarOku(g)
local q = g:GetAttribute("Quantity") or g:GetAttribute("Amount")
if type(q) == "number" then return q end
for _, d in ipairs(g:GetDescendants()) do
if d:IsA("TextLabel") or d:IsA("TextButton") then
local n = d.Text:match("^%s*[xX]?%s*(%d+)%s*$")
if n then return tonumber(n) end
end
end
return nil
end
local function envanterdeVarMi(itemAdi, adet)
local list = envList(); if not list then return true end
local g = list:FindFirstChild(itemAdi)
if not g then
for _, c in ipairs(list:GetChildren()) do
if c.Name:lower():find(itemAdi:lower(), 1, true) then g = c; break end
end
end
if not g then return false end
local q = guiMiktarOku(g)
if q == nil then return true end
return q >= adet
end
local duvarOncelik = { "Emerald Wall", "Magnetite Wall", "Crystal Wall", "Obsidian Wall", "Adurite Wall", "Iron Wall", "Stone Wall", "Ice Wall", "Wood Wall" }
local duvarMalzeme = {
["Wood Wall"] = { ["Log"] = 2 }, ["Ice Wall"] = { ["Ice Cube"] = 6 }, ["Stone Wall"] = { ["Stone"] = 6 },
["Iron Wall"] = { ["Iron"] = 1, ["Log"] = 5 }, ["Adurite Wall"] = { ["Adurite"] = 1, ["Stone"] = 12 },
["Crystal Wall"] = { ["Crystal Chunk"] = 9, ["Gold"] = 30 }, ["Obsidian Wall"] = { ["Obsidian"] = 6 },
["Magnetite Wall"] = { ["Magnetite"] = 1, ["Stone"] = 12 }, ["Emerald Wall"] = { ["Emerald"] = 9, ["Stone"] = 12 }
}
local function duvarYeterli(ad)
local m = duvarMalzeme[ad]; if not m then return true end
for i, a in pairs(m) do if not envanterdeVarMi(i, a) then return false end end
return true
end
local function enIyiDuvarBul()
if ayarlar.pitchDuvarTuru ~= "Auto" then return ayarlar.pitchDuvarTuru end
for _, d in ipairs(duvarOncelik) do if duvarYeterli(d) then return d end end
return "Wood Wall"
end
local PITCH_MENZIL, PITCH_YERLESTIRME_MAX, PITCH_ARALIK, PITCH_PIVOT_MIN = 35, 48, 0.34, 8.7
local duvarListe
local function duvarListeYukle()
if duvarListe then return duvarListe end
duvarListe = {}
pcall(function()
local data = require(ReplicatedStorage.Modules.data.itemData)
for k, v in pairs(data) do
if type(k) == "string" and type(v) == "table" and v.itemType == "building" and v.deployable
and k:find("Wall") and not k:find("Rubble") and type(v.recipe) == "table" then
table.insert(duvarListe, { ad = k, can = v.health or 0, recipe = v.recipe })
end
end
table.sort(duvarListe, function(x, y) return x.can > y.can end)
end)
if #duvarListe == 0 then duvarListe = { { ad = "Wood Wall", can = 200, recipe = { Log = 2 } } } end
return duvarListe
end
local function envMiktar(item)
local list = envList(); if not list then return nil end
local g = list:FindFirstChild(item)
if not g then return 0 end
return guiMiktarOku(g)
end
local function pitchDuvarSec()
local liste = duvarListeYukle()
local sec = ayarlar.pitchDuvarTuru
if sec and sec ~= "Auto" then
for _, d in ipairs(liste) do if d.ad == sec then return sec end end
end
for _, d in ipairs(liste) do
local tamam = true
for malzeme, adet in pairs(d.recipe) do
local q = envMiktar(malzeme)
if q == nil or q < adet * 2 then tamam = false; break end
end
if tamam then return d.ad end
end
return "Wood Wall"
end
local geoOnbellek = {}
local function duvarOlcu(ad)
if geoOnbellek[ad] then return geoOnbellek[ad] end
local g = { ince = "Z", T = 5.8, L = 33, cx = 0, cz = 0 }
pcall(function()
local kl = ReplicatedStorage:FindFirstChild("Deployables")
local tmpl = kl and kl:FindFirstChild(ad)
if not tmpl then return end
local pivot = tmpl:GetPivot()
local minX, maxX, minZ, maxZ = math.huge, -math.huge, math.huge, -math.huge
local bulundu = false
local function ekle(part)
local cf = pivot:ToObjectSpace(part.CFrame)
local h = part.Size / 2
for sx = -1, 1, 2 do for sz = -1, 1, 2 do for sy = -1, 1, 2 do
local p = cf * Vector3.new(h.X * sx, h.Y * sy, h.Z * sz)
minX = math.min(minX, p.X); maxX = math.max(maxX, p.X)
minZ = math.min(minZ, p.Z); maxZ = math.max(maxZ, p.Z)
end end end
bulundu = true
end
for _, d in ipairs(tmpl:GetDescendants()) do
if d:IsA("BasePart") and d.Name == "collisionBox" then ekle(d) end
end
if not bulundu then
for _, d in ipairs(tmpl:GetDescendants()) do
if d:IsA("BasePart") and d.Name ~= "snapPoint" and d.Name ~= "Reference" then ekle(d) end
end
end
if not bulundu then return end
local dx, dz = maxX - minX, maxZ - minZ
g.cx, g.cz = (minX + maxX) / 2, (minZ + maxZ) / 2
if dz <= dx then g.ince, g.T, g.L = "Z", dz, dx else g.ince, g.T, g.L = "X", dx, dz end
end)
geoOnbellek[ad] = g
return g
end
local function pitchHedefBul(hrp, char)
local en, enM, enSkor = nil, math.huge, math.huge
for _, p in ipairs(Players:GetPlayers()) do
local c = p.Character
if p ~= player and c then
local r = c:FindFirstChild("HumanoidRootPart"); local h = c:FindFirstChildOfClass("Humanoid")
if r and h and h.Health > 0 then
local m = (r.Position - hrp.Position).Magnitude
if m <= PITCH_MENZIL then
local dost = false
pcall(function() dost = tribeUyesiMi(c) end)
if not dost then
local v = r.AssemblyLinearVelocity
local skor = m
if Vector3.new(v.X, 0, v.Z).Magnitude < 2 then skor = skor - 5 end
if h.Health < 50 then skor = skor - 4 end
if skor < enSkor then en, enM, enSkor = r, m, skor end
end
end
end
end
end
return en, enM
end
local function pitchDurum(hedefRoot, yonSabit, isaretSabit)
local hp = hedefRoot.Position
local vel = hedefRoot.AssemblyLinearVelocity
local hiz = Vector3.new(vel.X, 0, vel.Z)
local ping = 0
pcall(function() ping = player:GetNetworkPing() end)
local ileri = math.clamp(ping + 0.05, 0, 0.35)
local tahmin = Vector3.new(hp.X + hiz.X * ileri, hp.Y - 3, hp.Z + hiz.Z * ileri)
local yon = yonSabit
if not yon then
if hiz.Magnitude > 2 then
yon = hiz.Unit
else
local l = hedefRoot.CFrame.LookVector
yon = Vector3.new(l.X, 0, l.Z)
yon = yon.Magnitude > 0.01 and yon.Unit or Vector3.new(0, 0, -1)
end
end
local sag = Vector3.new(-yon.Z, 0, yon.X)
local isaret = isaretSabit
if not isaret then isaret = (hiz:Dot(sag) >= 0) and 1 or -1 end
return tahmin, yon, sag, isaret
end
local function duvarCF(geo, tahmin, yon, sag, isaret, taraf, ekS, ekA)
local rot = CFrame.lookAt(Vector3.zero, yon)
if geo.ince == "X" then rot = rot * CFrame.Angles(0, math.pi / 2, 0) end
local a = geo.T / 2 + 0.4 + (ekA or 0)
local off = rot:VectorToWorldSpace(Vector3.new(geo.cx, 0, geo.cz))
local smax = math.max(geo.L / 2 - 3, 0)
local s = math.sqrt(math.max(PITCH_PIVOT_MIN ^ 2 - a ^ 2, 0)) + (ekS or 0)
local pos
while true do
local C = tahmin + yon * (a * taraf) + sag * (isaret * s)
pos = C - off
local d = Vector3.new(pos.X - tahmin.X, 0, pos.Z - tahmin.Z).Magnitude
if d >= PITCH_PIVOT_MIN or s >= smax then break end
s = s + 0.5
end
return CFrame.new(pos) * rot
end
local obbMod, cakRP, zeminRP
pcall(function() obbMod = require(ReplicatedStorage.Modules.util.obb) end)
pcall(function()
zeminRP = RaycastParams.new(); zeminRP.FilterType = Enum.RaycastFilterType.Include
zeminRP.FilterDescendantsInstances = { workspace.Terrain }; zeminRP.IgnoreWater = false
end)
pcall(function()
cakRP = OverlapParams.new(); cakRP.FilterType = Enum.RaycastFilterType.Include
local l = {}
for _, n in ipairs({ "Deployables", "Resources" }) do local f = workspace:FindFirstChild(n); if f then table.insert(l, f) end end
cakRP.FilterDescendantsInstances = l
end)
local CollectionService = game:GetService("CollectionService")
local function zeminY(pos)
if not zeminRP then return pos.Y end
local ok, h = pcall(function() return workspace:Raycast(Vector3.new(pos.X, pos.Y + 12, pos.Z), Vector3.new(0, -30, 0), zeminRP) end)
if ok and h then return h.Position.Y end
return nil
end
local function duvarCakisiyor(ad, cf)
if not obbMod or not cakRP then return false end
local ok, sonuc = pcall(function()
local kl = ReplicatedStorage:FindFirstChild("Deployables")
local tmpl = kl and kl:FindFirstChild(ad)
if not tmpl then return false end
local pv = tmpl:GetPivot()
local kutular = {}
for _, d in ipairs(tmpl:GetChildren()) do
if d:IsA("BasePart") and d.Name == "collisionBox" then
table.insert(kutular, obbMod.fromCFrame(cf * (pv:Inverse() * d.CFrame), d.Size, d:GetAttribute("metaData"), d.Shape))
end
end
if #kutular == 0 then return false end
for _, p in ipairs(workspace:GetPartBoundsInRadius(cf.Position, 40, cakRP)) do
if CollectionService:HasTag(p, "collisionBox") then
local o = obbMod.fromCFrame(p.CFrame, p.Size, p:GetAttribute("metaData"), p.Shape)
for _, k in ipairs(kutular) do if obbMod.intersects(k, o) then return true end end
end
end
return false
end)
return ok and sonuc or false
end
local function duvarHazir(ad, geo, tahmin, yon, sag, isaret, taraf)
local denemeler = { { 0, 0 }, { 1.5, 0 }, { 3, 0 }, { 0, 0.5 }, { 1.5, 0.5 }, { 3, 1 } }
local ilk
for _, d in ipairs(denemeler) do
local cf = duvarCF(geo, tahmin, yon, sag, isaret, taraf, d[1], d[2])
local gy = zeminY(cf.Position)
if not gy then return nil end
cf = CFrame.new(cf.Position.X, gy, cf.Position.Z) * cf.Rotation
ilk = ilk or cf
if not duvarCakisiyor(ad, cf) then return cf end
end
return ilk
end
local sonDuvarlar, gorulenToplam, depBagli = {}, 0, false
local function depDinle()
if depBagli then return end
local dep = workspace:FindFirstChild("Deployables")
if not dep then return end
depBagli = true
local c = dep.ChildAdded:Connect(function(m)
task.spawn(function()
task.wait(0.03)
pcall(function()
if m:IsA("Model") and m.Name:find("Wall") then
gorulenToplam = gorulenToplam + 1
table.insert(sonDuvarlar, { pos = m:GetPivot().Position, t = os.clock() })
if #sonDuvarlar > 16 then table.remove(sonDuvarlar, 1) end
end
end)
end)
end)
table.insert(ekTemizle, function() c:Disconnect() end)
end
local function duvarGorundu(pos, since)
for _, e in ipairs(sonDuvarlar) do
if e.t >= since and (e.pos - pos).Magnitude < 1.5 then return true end
end
return false
end
local function pingAl() local p = 0; pcall(function() p = player:GetNetworkPing() end); return p end
local function pitchGonder(ad, cf)
local mr = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
if not mr or (cf.Position - mr.Position).Magnitude > PITCH_YERLESTIRME_MAX then return false end
return pcall(function() packets.PlaceStructure.send({ cframe = cf, buildingName = ad }) end)
end
local function pitchDalgasi(hedefRoot)
depDinle()
local ad = pitchDuvarSec()
local geo = duvarOlcu(ad)
local tahmin, yon, sag, isaret = pitchDurum(hedefRoot)
local onCF = duvarHazir(ad, geo, tahmin, yon, sag, isaret, 1)
if not onCF then return false end
local t1 = os.clock()
if not pitchGonder(ad, onCF) then return false end
task.wait(math.max(PITCH_ARALIK, pingAl() + 0.12))
if not hedefRoot.Parent then return false end
local onTamam = duvarGorundu(onCF.Position, t1)
if not onTamam and gorulenToplam > 0 then
tahmin, yon, sag, isaret = pitchDurum(hedefRoot, yon, isaret)
onCF = duvarHazir(ad, geo, tahmin, yon, sag, isaret, 1) or onCF
t1 = os.clock()
pitchGonder(ad, onCF)
task.wait(math.max(PITCH_ARALIK, pingAl() + 0.12))
if not hedefRoot.Parent then return false end
onTamam = duvarGorundu(onCF.Position, t1)
end
tahmin, yon, sag, isaret = pitchDurum(hedefRoot, yon, isaret)
if Vector3.new(tahmin.X - onCF.Position.X, 0, tahmin.Z - onCF.Position.Z).Magnitude > 16 then return false end
local arkaCF = duvarHazir(ad, geo, tahmin, yon, sag, isaret, -1)
if arkaCF then pitchGonder(ad, arkaCF) end
return onTamam
end
local function pitchTetikle()
tribeDinleBaslat()
local char = player.Character; local hrp = char and char:FindFirstChild("HumanoidRootPart"); local hum = char and char:FindFirstChildOfClass("Humanoid")
if not hrp or not hum or hum.Health <= 0 then return end
local hedefRoot, hedefMesafe = pitchHedefBul(hrp, char)
if not hedefRoot then bildir("Yakin dusman yok", "hata"); return end
bildir("Pitch: " .. pitchDuvarSec() .. " (" .. math.floor(hedefMesafe) .. " stud)", "basari")
task.spawn(function() pcall(pitchDalgasi, hedefRoot) end)
end
local killauraAnimCache
local function killauraAnimasyonOyna()
local char = player.Character
if not char then return end
local tool = char:FindFirstChildWhichIsA("Tool")
if not tool then return end
pcall(function() tool:Activate() end)
pcall(function()
local hum = char:FindFirstChildOfClass("Humanoid")
local animator = hum and (hum:FindFirstChildOfClass("Animator") or Instance.new("Animator", hum))
if not animator then return end
local anim
for _, d in ipairs(tool:GetDescendants()) do
if d:IsA("Animation") and d.AnimationId ~= "" then
local n = d.Name:lower()
if n:find("swing") or n:find("attack") or n:find("hit") or n:find("slash") then anim = d; break end
anim = anim or d
end
end
if not anim then return end
killauraAnimCache = killauraAnimCache or {}
local tr = killauraAnimCache[anim]
if not tr then tr = animator:LoadAnimation(anim); killauraAnimCache[anim] = tr end
if not tr.IsPlaying then tr:Play() end
end)
end
local killauraHedefLabel
toggleEkle(pages.Combat, 1, 2, "KILLAURA", "killauraAktif")
inputEkle(pages.Combat, 2, 2, "Menzil (Stud):", "killauraMenzil", false, 5, 50)
toggleEkle(pages.Combat, 1, 34, "NPC VUR", "killauraNPC")
inputEkle(pages.Combat, 2, 34, "Vurus CPS:", "killauraCps", false, 1, 30)
toggleEkle(pages.Combat, 1, 66, "PLAYER VUR (PVP)", "killauraPlayer", function(v) if v then tribeDinleBaslat() end end)
killauraHedefLabel = Instance.new("TextLabel", pages.Combat)
killauraHedefLabel.Size = UDim2.new(0.49, 0, 0, 26); killauraHedefLabel.Position = UDim2.new(0.51, 0, 0, 66)
killauraHedefLabel.BackgroundColor3 = TEMA.ustBar; killauraHedefLabel.Text = "Hedef: 0"
killauraHedefLabel.TextColor3 = TEMA.altYazi; killauraHedefLabel.Font = Enum.Font.Code; killauraHedefLabel.TextSize = 11
Instance.new("UICorner", killauraHedefLabel).CornerRadius = UDim.new(0, 5)
toggleEkle(pages.Combat, 1, 98, "TRIBE FILTRE", "tribeKontrol")
toggleEkle(pages.Combat, 1, 130, "AUTO-PITCH", "autoPitch", function(v)
if v then tribeDinleBaslat() end
end)
local function seciciEkle(sutun, yPos, etiket, anahtar, secenekler)
local b = Instance.new("TextButton", pages.Combat)
b.Size = UDim2.new(0.49, 0, 0, 26); b.Position = UDim2.new(sutun == 1 and 0 or 0.51, 0, 0, yPos)
b.BackgroundColor3 = TEMA.elemanAktif; b.TextColor3 = TEMA.yazi; b.Font = Enum.Font.Code; b.TextSize = 10
Instance.new("UICorner", b).CornerRadius = UDim.new(0, 5)
local function g() b.Text = etiket .. ": " .. tostring(ayarlar[anahtar]) end
g(); table.insert(uiSenkron, g)
b.MouseButton1Click:Connect(function()
local i = 1
for j, v in ipairs(secenekler) do if v == ayarlar[anahtar] then i = j; break end end
ayarlar[anahtar] = secenekler[(i % #secenekler) + 1]; g()
end)
end
local duvarSecenekleri = { "Auto" }
for _, d in ipairs(duvarListeYukle()) do table.insert(duvarSecenekleri, d.ad) end
seciciEkle(2, 130, "Duvar", "pitchDuvarTuru", duvarSecenekleri)
local pitchKeyHolder = Instance.new("Frame", pages.Combat)
pitchKeyHolder.Size = UDim2.new(0.49, 0, 0, 26); pitchKeyHolder.Position = UDim2.new(0, 0, 0, 162)
pitchKeyHolder.BackgroundColor3 = TEMA.ustBar
Instance.new("UICorner", pitchKeyHolder).CornerRadius = UDim.new(0, 5)
local pitchKeyLbl = Instance.new("TextLabel", pitchKeyHolder)
pitchKeyLbl.Size = UDim2.new(0.56, 0, 1, 0); pitchKeyLbl.Position = UDim2.new(0, 6, 0, 0); pitchKeyLbl.BackgroundTransparency = 1
pitchKeyLbl.Text = "Pitch Tus:"; pitchKeyLbl.TextColor3 = TEMA.altYazi; pitchKeyLbl.Font = Enum.Font.Code; pitchKeyLbl.TextSize = 11
pitchKeyLbl.TextXAlignment = Enum.TextXAlignment.Left
local pitchKeyBtn = Instance.new("TextButton", pitchKeyHolder)
pitchKeyBtn.Size = UDim2.new(0.40, 0, 0, 20); pitchKeyBtn.Position = UDim2.new(0.58, 0, 0, 3)
pitchKeyBtn.BackgroundColor3 = TEMA.vurgu; pitchKeyBtn.Text = ayarlar.pitchTusu.Name; pitchKeyBtn.TextColor3 = Color3.new(1, 1, 1)
pitchKeyBtn.Font = Enum.Font.Code; pitchKeyBtn.TextSize = 11
Instance.new("UICorner", pitchKeyBtn).CornerRadius = UDim.new(0, 4)
table.insert(uiSenkron, function() pitchKeyBtn.Text = ayarlar.pitchTusu.Name end)
local pitchTusBekleniyor = false
pitchKeyBtn.MouseButton1Click:Connect(function()
pitchTusBekleniyor = true; pitchKeyBtn.Text = "BAS..."; pitchKeyBtn.BackgroundColor3 = Color3.fromRGB(185, 125, 30)
end)
local pitchConn = UserInputService.InputBegan:Connect(function(input, gpe)
if pitchTusBekleniyor and input.UserInputType == Enum.UserInputType.Keyboard then
pitchTusBekleniyor = false; ayarlar.pitchTusu = input.KeyCode
pitchKeyBtn.Text = input.KeyCode.Name; pitchKeyBtn.BackgroundColor3 = TEMA.vurgu
bildir("Pitch tusu: " .. input.KeyCode.Name, "basari")
return
end
if gpe then return end
if input.KeyCode == ayarlar.pitchTusu then pitchTetikle() end
end)
table.insert(ekTemizle, function() pitchConn:Disconnect() end)
task.spawn(function()
while scriptCalisiyor do
if not ayarlar.killauraAktif then
killauraHedefLabel.Text = "Hedef: 0"; killauraHedefLabel.TextColor3 = TEMA.altYazi
task.wait(0.1); continue
end
local char = player.Character; local hrp = char and char:FindFirstChild("HumanoidRootPart"); local hum = char and char:FindFirstChildOfClass("Humanoid")
if not hrp or not hum or hum.Health <= 0 then task.wait(0.2); continue end
local hedefler, kollar = {}, {}
local enYakinMesafe, enYakinPos = math.huge, nil
if ayarlar.killauraNPC then
local hc = workspace:FindFirstChild("HumanoidCritters"); local c = workspace:FindFirstChild("Critters")
if hc then table.insert(kollar, hc) end; if c then table.insert(kollar, c) end
end
if ayarlar.killauraPlayer then local p = workspace:FindFirstChild("Players"); if p then table.insert(kollar, p) end end
for _, kol in ipairs(kollar) do
for _, e in ipairs(kol:GetChildren()) do
if e == char or tribeUyesiMi(e) then continue end
local r = e:FindFirstChild("HumanoidRootPart") or e:FindFirstChildWhichIsA("BasePart")
if r and (r.Position - hrp.Position).Magnitude <= ayarlar.killauraMenzil then
local eid = e:GetAttribute("EntityID") or e:GetAttribute("entityID")
if not eid then
for _, d in ipairs(e:GetDescendants()) do
local did = d:GetAttribute("EntityID") or d:GetAttribute("entityID")
if did then eid = did; break end
end
end
if eid then
table.insert(hedefler, eid)
local m = (r.Position - hrp.Position).Magnitude
if m < enYakinMesafe then enYakinMesafe = m; enYakinPos = r.Position end
end
end
end
end
killauraHedefLabel.Text = "Hedef: " .. #hedefler
killauraHedefLabel.TextColor3 = #hedefler > 0 and TEMA.acik or TEMA.altYazi
if #hedefler > 0 then
pcall(function()
local bakis = hrp.CFrame
if enYakinPos then
local d = Vector3.new(enYakinPos.X, hrp.Position.Y, enYakinPos.Z)
if (d - hrp.Position).Magnitude > 0.1 then bakis = CFrame.lookAt(hrp.Position, d) end
end
packets.SwingTool.send({ entityIDs = hedefler, playerStates = {}, cframe = bakis, timestamp = workspace:GetServerTimeNow() })
killauraAnimasyonOyna()
end)
end
task.wait(1 / math.max(1, ayarlar.killauraCps))
end
end)
task.spawn(function()
while scriptCalisiyor do
if not ayarlar.autoPitch then
task.wait(0.2)
else
local bekle = 0.15
pcall(function()
local char = player.Character; local hrp = char and char:FindFirstChild("HumanoidRootPart"); local hum = char and char:FindFirstChildOfClass("Humanoid")
if not hrp or not hum or hum.Health <= 0 then return end
local hedefRoot = pitchHedefBul(hrp, char)
if hedefRoot then
local basari = pitchDalgasi(hedefRoot)
bekle = basari and 1.0 or 0.4
end
end)
task.wait(bekle)
end
end
end)
table.insert(ekHooks, function() if ayarlar.killauraPlayer or ayarlar.autoPitch or ayarlar.espOyuncu then tribeDinleBaslat() end end)
end
do
local marketCache, marketSonFirsatlar = {}, {}
local itemIdMap, itemNameMap = {}, {}
pcall(function()
local idMod = require(ReplicatedStorage.Modules.data.itemData)
if type(idMod) == "table" then
for k, v in pairs(idMod) do
if type(v) == "table" and type(v.id) == "number" then itemIdMap[k] = v.id; itemNameMap[v.id] = k
elseif type(v) == "number" and type(k) == "string" then itemIdMap[k] = v; itemNameMap[v] = k end
end
end
end)
local marketDinleBaslat
toggleEkle(pages.Market, 1, 2, "MARKET SNIPER", "marketSniper", function(v) if v then marketDinleBaslat() end end)
toggleEkle(pages.Market, 1, 34, "OTO AL", "marketOtoAl")
toggleEkle(pages.Market, 1, 66, "SAFE MOD", "marketSafeMod")
toggleEkle(pages.Market, 1, 98, "FULL TARAMA", "marketFullTarama")
inputEkle(pages.Market, 2, 2, "Esik (%):", "marketEsik", false, 10, 95)
inputEkle(pages.Market, 2, 34, "Max Fiyat:", "marketMaxFiyat", false, 1, nil)
inputEkle(pages.Market, 2, 66, "Tarama Aralik:", "marketTaramaAralik", false, 5, 60)
inputEkle(pages.Market, 2, 98, "Max Adet:", "marketMaxAdet", false, 1, 99)
local marketItemBox = Instance.new("TextBox", pages.Market)
marketItemBox.Size = UDim2.new(0.65, 0, 0, 26); marketItemBox.Position = UDim2.new(0, 0, 0, 162)
marketItemBox.BackgroundColor3 = TEMA.eleman; marketItemBox.PlaceholderText = "Item ID veya isim..."; marketItemBox.Text = ""
marketItemBox.TextColor3 = TEMA.yazi; marketItemBox.Font = Enum.Font.Code; marketItemBox.TextSize = 11; marketItemBox.ClearTextOnFocus = false
Instance.new("UICorner", marketItemBox).CornerRadius = UDim.new(0, 5)
local marketEkleBtn = Instance.new("TextButton", pages.Market)
marketEkleBtn.Size = UDim2.new(0.33, 0, 0, 26); marketEkleBtn.Position = UDim2.new(0.67, 0, 0, 162)
marketEkleBtn.BackgroundColor3 = TEMA.acik; marketEkleBtn.Text = "TAKIBE EKLE"; marketEkleBtn.TextColor3 = Color3.new(1, 1, 1)
marketEkleBtn.Font = Enum.Font.Code; marketEkleBtn.TextSize = 11
Instance.new("UICorner", marketEkleBtn).CornerRadius = UDim.new(0, 5)
local function listeKutusu(yPos)
local sf = Instance.new("ScrollingFrame", pages.Market)
sf.Size = UDim2.new(1, 0, 0, 80); sf.Position = UDim2.new(0, 0, 0, yPos)
sf.BackgroundColor3 = TEMA.ustBar; sf.BorderSizePixel = 0; sf.ScrollBarThickness = 3
sf.CanvasSize = UDim2.new(0, 0, 0, 0); sf.AutomaticCanvasSize = Enum.AutomaticSize.Y
Instance.new("UICorner", sf).CornerRadius = UDim.new(0, 5)
local ly = Instance.new("UIListLayout", sf); ly.Padding = UDim.new(0, 2); ly.SortOrder = Enum.SortOrder.LayoutOrder
return sf
end
local marketListe = listeKutusu(194)
local marketFirsatlar = listeKutusu(280)
local function marketFirsatYenile()
for _, c in ipairs(marketFirsatlar:GetChildren()) do if c:IsA("TextLabel") then c:Destroy() end end
for i, f in ipairs(marketSonFirsatlar) do
local l = Instance.new("TextLabel", marketFirsatlar); l.LayoutOrder = i; l.Size = UDim2.new(1, -4, 0, 20)
l.BackgroundColor3 = TEMA.eleman
l.Text = string.format("  %s - %.0f coin (RAP %.0f, -%%%.0f)", f.isim, f.fiyat, f.rap, f.indirim)
l.TextColor3 = Color3.fromRGB(80, 220, 100); l.Font = Enum.Font.Code; l.TextSize = 10; l.TextXAlignment = Enum.TextXAlignment.Left
Instance.new("UICorner", l).CornerRadius = UDim.new(0, 4)
end
end
local function marketListeYenile()
for _, c in ipairs(marketListe:GetChildren()) do if c:IsA("TextButton") then c:Destroy() end end
for i, id in ipairs(ayarlar.marketTakipListesi) do
local b = Instance.new("TextButton", marketListe); b.LayoutOrder = i; b.Size = UDim2.new(1, -4, 0, 22)
b.BackgroundColor3 = TEMA.eleman; b.Text = "X  " .. (itemNameMap[id] or ("ID:" .. id))
b.TextColor3 = TEMA.yazi; b.Font = Enum.Font.Code; b.TextSize = 10; b.TextXAlignment = Enum.TextXAlignment.Left
Instance.new("UICorner", b).CornerRadius = UDim.new(0, 4)
b.MouseButton1Click:Connect(function() table.remove(ayarlar.marketTakipListesi, i); marketListeYenile() end)
end
end
marketListeYenile()
table.insert(ekHooks, marketListeYenile)
marketEkleBtn.MouseButton1Click:Connect(function()
local txt = marketItemBox.Text; if txt == "" then return end
local id = tonumber(txt) or itemIdMap[txt]
if not id then bildir("Item bulunamadi: " .. txt, "hata"); return end
for _, v in ipairs(ayarlar.marketTakipListesi) do if v == id then bildir("Zaten takipte", "bilgi"); return end end
table.insert(ayarlar.marketTakipListesi, id); marketItemBox.Text = ""
bildir("Eklendi: " .. (itemNameMap[id] or tostring(id)), "basari"); marketListeYenile()
end)
local marketGorulen, marketGorulenSayi = {}, 0
local marketFullKuyruk, marketKuyrukSet, marketBrowseSkip = {}, {}, 0
local function listingAnahtar(id)
if type(id) == "table" then return tostring(id.first) .. "-" .. tostring(id.second) .. "-" .. tostring(id.third) end
return tostring(id)
end
local function marketIsle(data)
if not data then return end
if data.browse and data.browse.items then
for _, b in ipairs(data.browse.items) do
if b.itemId and not marketKuyrukSet[b.itemId] then marketKuyrukSet[b.itemId] = true; table.insert(marketFullKuyruk, b.itemId) end
end
local sonraki = (data.browse.skip or 0) + #data.browse.items
if #data.browse.items == 0 or sonraki >= (data.browse.total or 0) then marketBrowseSkip = 0 else marketBrowseSkip = sonraki end
end
if not data.item then return end
local it = data.item; if not it.itemId then return end
local rap = 0
if it.rapHistoryTenths and #it.rapHistoryTenths > 0 then
local t, s2 = 0, 0
for i = math.max(1, #it.rapHistoryTenths - 9), #it.rapHistoryTenths do t = t + it.rapHistoryTenths[i]; s2 = s2 + 1 end
rap = s2 > 0 and (t / s2) or 0
end
if ayarlar.marketSafeMod and rap < 10 then return end
marketCache[it.itemId] = { rap = rap, listings = it.listings or {}, sonKontrol = os.time() }
if ayarlar.marketSniper and rap > 0 then
if marketGorulenSayi > 1000 then marketGorulen = {}; marketGorulenSayi = 0 end
for _, lst in ipairs(it.listings or {}) do
if lst.userId == player.UserId then continue end
if lst.priceTenths and lst.quantity and lst.priceTenths > 0 then
local anahtar = listingAnahtar(lst.listingId)
if not marketGorulen[anahtar] then
local indirim = (1 - (lst.priceTenths / rap)) * 100
if indirim >= ayarlar.marketEsik then
local fiyatCoin = lst.priceTenths / 10
if fiyatCoin <= ayarlar.marketMaxFiyat then
marketGorulen[anahtar] = true; marketGorulenSayi = marketGorulenSayi + 1
local isim = itemNameMap[it.itemId] or ("ID:" .. tostring(it.itemId))
table.insert(marketSonFirsatlar, 1, { isim = isim, fiyat = fiyatCoin, rap = rap / 10, indirim = indirim, listingId = lst.listingId, quantity = lst.quantity, zaman = os.time() })
while #marketSonFirsatlar > 20 do table.remove(marketSonFirsatlar) end
bildir(string.format("FIRSAT: %s %.0f c (-%%%.0f)", isim, fiyatCoin, indirim), "basari")
marketFirsatYenile()
if ayarlar.marketOtoAl then
pcall(function() packets.MarketRequest.send({ buy = { listingId = lst.listingId, quantity = math.min(lst.quantity, ayarlar.marketMaxAdet), expectedPriceTenths = lst.priceTenths } }) end)
end
end
end
end
end
end
end
end
local marketDinleniyor = false
marketDinleBaslat = function()
if marketDinleniyor then return end
marketDinleniyor = true
pcall(function()
if packets.MarketPayload and packets.MarketPayload.listen then
packets.MarketPayload.listen(function(data)
if scriptCalisiyor then pcall(marketIsle, data) end
end)
end
end)
end
end
do
local Lighting = game:GetService("Lighting")
local fpsKategoriler = { golge = "fpsGolge", materyal = "fpsMateryal", efekt = "fpsEfekt", sis = "fpsSis", kalite = "fpsKalite" }
local fpsOrj, fpsVersiyon = {}, {}
for kat in pairs(fpsKategoriler) do fpsOrj[kat] = setmetatable({}, { __mode = "k" }); fpsVersiyon[kat] = 0 end
local fpsEfektSiniflari = { "ParticleEmitter", "Trail", "Beam", "Smoke", "Fire", "Sparkles", "BloomEffect", "BlurEffect", "DepthOfFieldEffect", "SunRaysEffect" }
local function fpsKaydet(kat, inst, prop, yeni)
local ok, eski = pcall(function() return inst[prop] end)
if not ok then return end
local t = fpsOrj[kat][inst]; if not t then t = {}; fpsOrj[kat][inst] = t end
if t[prop] == nil then t[prop] = eski end
pcall(function() inst[prop] = yeni end)
end
local function fpsNesne(kat, o)
if kat == "golge" then
if o:IsA("BasePart") then fpsKaydet(kat, o, "CastShadow", false) end
elseif kat == "materyal" then
if o:IsA("BasePart") and not o:IsA("Terrain") and not o:IsDescendantOf(markerKlasor) then
fpsKaydet(kat, o, "Material", Enum.Material.SmoothPlastic); fpsKaydet(kat, o, "Reflectance", 0)
end
elseif kat == "efekt" then
for _, s in ipairs(fpsEfektSiniflari) do if o:IsA(s) then fpsKaydet(kat, o, "Enabled", false); break end end
elseif kat == "sis" then
if o:IsA("Atmosphere") then fpsKaydet(kat, o, "Density", 0); fpsKaydet(kat, o, "Haze", 0) end
end
end
local function fpsGeriAl(kat)
fpsVersiyon[kat] = fpsVersiyon[kat] + 1
for inst, props in pairs(fpsOrj[kat]) do
for p, val in pairs(props) do pcall(function() inst[p] = val end) end
end
table.clear(fpsOrj[kat])
end
local function fpsUygula(kat)
if not ayarlar[fpsKategoriler[kat]] then fpsGeriAl(kat); return end
fpsVersiyon[kat] = fpsVersiyon[kat] + 1; local v = fpsVersiyon[kat]
if kat == "golge" then fpsKaydet(kat, Lighting, "GlobalShadows", false)
elseif kat == "sis" then fpsKaydet(kat, Lighting, "FogEnd", 9e9)
elseif kat == "kalite" then pcall(function() fpsKaydet(kat, settings().Rendering, "QualityLevel", Enum.QualityLevel.Level01) end); return end
task.spawn(function()
local n = 0
for _, kok in ipairs({ workspace, Lighting }) do
for _, o in ipairs(kok:GetDescendants()) do
if fpsVersiyon[kat] ~= v or not scriptCalisiyor then return end
fpsNesne(kat, o); n = n + 1
if n % 400 == 0 then task.wait() end
end
end
end)
end
local function fpsYeniNesne(o)
for kat, anahtar in pairs(fpsKategoriler) do
if kat ~= "kalite" and ayarlar[anahtar] then fpsNesne(kat, o) end
end
end
local fpsConn1 = workspace.DescendantAdded:Connect(fpsYeniNesne)
local fpsConn2 = Lighting.DescendantAdded:Connect(fpsYeniNesne)
local function fpsHepsiniUygula() for kat in pairs(fpsKategoriler) do fpsUygula(kat) end end
local function fpsTemizle()
if fpsConn1 then fpsConn1:Disconnect() end; if fpsConn2 then fpsConn2:Disconnect() end
for kat in pairs(fpsKategoriler) do fpsGeriAl(kat) end
end
table.insert(ekHooks, fpsHepsiniUygula)
table.insert(ekTemizle, fpsTemizle)
toggleEkle(pages.Ayarlar, 1, 2, "GOLGE KALDIR", "fpsGolge", function() fpsUygula("golge") end)
toggleEkle(pages.Ayarlar, 2, 2, "EFEKT KAPAT", "fpsEfekt", function() fpsUygula("efekt") end)
toggleEkle(pages.Ayarlar, 1, 34, "MATERYAL SADE", "fpsMateryal", function() fpsUygula("materyal") end)
toggleEkle(pages.Ayarlar, 2, 34, "SIS KALDIR", "fpsSis", function() fpsUygula("sis") end)
toggleEkle(pages.Ayarlar, 1, 66, "DUSUK KALITE", "fpsKalite", function() fpsUygula("kalite") end)
local fpsHepsiBtn = Instance.new("TextButton", pages.Ayarlar)
fpsHepsiBtn.Size = UDim2.new(0.49, 0, 0, 26); fpsHepsiBtn.Position = UDim2.new(0.51, 0, 0, 66)
fpsHepsiBtn.TextColor3 = Color3.new(1, 1, 1); fpsHepsiBtn.Font = Enum.Font.Code; fpsHepsiBtn.TextSize = 11
Instance.new("UICorner", fpsHepsiBtn).CornerRadius = UDim.new(0, 5)
local function fpsHepsiAcikMi() for _, a in pairs(fpsKategoriler) do if not ayarlar[a] then return false end end return true end
table.insert(uiSenkron, function()
local hepsi = fpsHepsiAcikMi()
fpsHepsiBtn.Text = hepsi and "HEPSINI KAPAT" or "HEPSINI AC"
fpsHepsiBtn.BackgroundColor3 = hepsi and TEMA.kapali or TEMA.vurgu
end)
fpsHepsiBtn.Text = "HEPSINI AC"; fpsHepsiBtn.BackgroundColor3 = TEMA.vurgu
fpsHepsiBtn.MouseButton1Click:Connect(function()
local yeni = not fpsHepsiAcikMi()
for _, a in pairs(fpsKategoriler) do ayarlar[a] = yeni end
fpsHepsiniUygula()
for _, fn in ipairs(uiSenkron) do fn() end
bildir(yeni and "FPS boost acildi" or "Orijinal ayarlar geri yuklendi", "basari")
end)
end
local cfgBox = Instance.new("TextBox", pages.Config)
cfgBox.Size = UDim2.new(0.74, 0, 0, 26); cfgBox.Position = UDim2.new(0, 0, 0, 0)
cfgBox.BackgroundColor3 = TEMA.eleman; cfgBox.PlaceholderText = "Config adi..."; cfgBox.Text = ""
cfgBox.TextColor3 = TEMA.yazi; cfgBox.Font = Enum.Font.Code; cfgBox.TextSize = 11
Instance.new("UICorner", cfgBox).CornerRadius = UDim.new(0, 5)
local cfgSaveBtn = Instance.new("TextButton", pages.Config)
cfgSaveBtn.Size = UDim2.new(0.24, 0, 0, 26); cfgSaveBtn.Position = UDim2.new(0.76, 0, 0, 0)
cfgSaveBtn.BackgroundColor3 = TEMA.acik; cfgSaveBtn.Text = "KAYDET"; cfgSaveBtn.TextColor3 = Color3.new(1, 1, 1)
cfgSaveBtn.Font = Enum.Font.Code; cfgSaveBtn.TextSize = 11
Instance.new("UICorner", cfgSaveBtn).CornerRadius = UDim.new(0, 5)
local cfgListScroll = Instance.new("ScrollingFrame", pages.Config)
cfgListScroll.Size = UDim2.new(1, 0, 1, -32); cfgListScroll.Position = UDim2.new(0, 0, 0, 32)
cfgListScroll.BackgroundColor3 = TEMA.ustBar; cfgListScroll.BorderSizePixel = 0; cfgListScroll.ScrollBarThickness = 4
cfgListScroll.CanvasSize = UDim2.new(0, 0, 0, 0); cfgListScroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
Instance.new("UICorner", cfgListScroll).CornerRadius = UDim.new(0, 6)
local cfgLayout = Instance.new("UIListLayout", cfgListScroll); cfgLayout.Padding = UDim.new(0, 4); cfgLayout.SortOrder = Enum.SortOrder.Name
local function autoLoadOku()
if dosyaDestegi and isfile(AUTOLOAD_DOSYA) then return readfile(AUTOLOAD_DOSYA) end
return ""
end
local function configYukle(ad)
if not dosyaDestegi then return end
local yol = CONFIG_KLASOR .. "/" .. ad .. ".json"
if not isfile(yol) then return end
local ok, veri = pcall(function() return HttpService:JSONDecode(readfile(yol)) end)
if not ok or type(veri) ~= "table" then return end
if veri.ayarlar then
for k, v in pairs(veri.ayarlar) do
if (k == "eatTusu" or k == "pitchTusu" or k == "boltTusu") and Enum.KeyCode[v] then ayarlar[k] = Enum.KeyCode[v]
elseif ayarlar[k] ~= nil and k ~= "guiTusu" then ayarlar[k] = v end
end
end
ayarlar.pathAktif = false; ayarlar.autoClickAktif = false; ayarlar.killauraAktif = false; ayarlar.autoPitch = false
ayarlar.eventYuru = false; ayarlar.yayAim = false
ayarlar.ciftlikEkim = false; ayarlar.ciftlikHasat = false; ayarlar.ciftlikKos = false
if veri.seciliItemler then
for k, v in pairs(veri.seciliItemler) do
seciliItemler[k] = v
if itemButonlari[k] then itemButonlari[k].BackgroundColor3 = v and TEMA.acik or TEMA.eleman end
end
end
if veri.pathNoktalari then pathNoktalari = veri.pathNoktalari; markerlariYenile() end
for _, fn in ipairs(uiSenkron) do fn() end
for _, fn in ipairs(ekHooks) do pcall(fn) end
espTemizleHepsi(); espGuncelle()
end
do
local RS = ReplicatedStorage
local UIS = UserInputService
local gameUtil, itemData, toolbar, oyunFn
pcall(function() gameUtil = require(RS.Modules.util.gameUtil) end)
pcall(function() itemData = require(RS.Modules.data.itemData) end)
pcall(function() toolbar = require(RS.Game.toolbar) end)
pcall(function() oyunFn = require(RS.Game.functions) end)
local espGui = Instance.new("ScreenGui"); espGui.Name = "BoogaEventEsp"; espGui.ResetOnSpawn = false
pcall(function() espGui.Parent = (gethui and gethui()) or game:GetService("CoreGui") end)
if not espGui.Parent then espGui.Parent = player:WaitForChild("PlayerGui") end
local eventDurumLabel = Instance.new("TextLabel", pages.Event)
eventDurumLabel.Size = UDim2.new(1, 0, 0, 22); eventDurumLabel.Position = UDim2.new(0, 0, 0, 108)
eventDurumLabel.BackgroundTransparency = 1; eventDurumLabel.TextColor3 = TEMA.altYazi
eventDurumLabel.Font = Enum.Font.Code; eventDurumLabel.TextSize = 10; eventDurumLabel.TextWrapped = true
eventDurumLabel.Text = "Bolt tusu Combat sekmesinde. Energy Bolt secili olmali."
local function eventDurum(s) eventDurumLabel.Text = s end
local function eBenimRoot() local c = player.Character; return c and c:FindFirstChild("HumanoidRootPart") end
local function takim(p)
local v
pcall(function() v = p:GetAttribute("team") end)
if v == nil then pcall(function() local o = p:FindFirstChild("team"); v = o and o.Value end) end
return v
end
local function dostMu(p)
local a, b = takim(player), takim(p)
return a ~= nil and a ~= "NoTribe" and a == b
end
local function konum(obj)
if obj:IsA("Model") then return obj:GetPivot().Position end
return obj.Position
end
local function adPart(obj)
if obj:IsA("BasePart") then return obj end
return obj.PrimaryPart or obj:FindFirstChildWhichIsA("BasePart", true)
end
local function enYakinDusman(menzil)
local mr = eBenimRoot(); if not mr then return nil end
local en, enM = nil, menzil
for _, p in ipairs(Players:GetPlayers()) do
local c = p ~= player and p.Character
if c then
local r = c:FindFirstChild("HumanoidRootPart"); local h = c:FindFirstChildOfClass("Humanoid")
if r and h and h.Health > 0 and not dostMu(p) then
local m = (r.Position - mr.Position).Magnitude
if m < enM then en, enM = p, m end
end
end
end
return en, enM
end
local KLASORLER = { "Presents", "Meteors" }
local function etkinlikler()
local out = {}
for _, n in ipairs(KLASORLER) do
local f = workspace:FindFirstChild(n)
if f then
for _, c in ipairs(f:GetChildren()) do
if c:IsA("Model") or c:IsA("BasePart") then table.insert(out, { obj = c, ad = n }) end
end
end
end
for _, c in ipairs(workspace:GetChildren()) do
if (c:IsA("Model") or c:IsA("BasePart")) and not c:FindFirstChildOfClass("Humanoid") then
local nm = c.Name:lower()
if nm:find("chest") or nm:find("present") or nm:find("gift") then table.insert(out, { obj = c, ad = c.Name }) end
end
end
return out
end
local espNesne = {}
local function espTemizle()
for o, e in pairs(espNesne) do pcall(function() e.hl:Destroy(); e.bb:Destroy() end); espNesne[o] = nil end
end
local function espGuncelle()
if not ayarlar.eventEsp then espTemizle(); return end
local mr = eBenimRoot()
local canli = {}
for _, e in ipairs(etkinlikler()) do
local o = e.obj
canli[o] = true
local d = e.ad
if not espNesne[o] then
local part = adPart(o)
if part then
local hl = Instance.new("Highlight"); hl.FillColor = Color3.fromRGB(255, 215, 0); hl.OutlineColor = Color3.new(1, 1, 1)
hl.FillTransparency = 0.6; hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop; hl.Adornee = o; hl.Parent = espGui
local bb = Instance.new("BillboardGui"); bb.Size = UDim2.new(0, 120, 0, 20); bb.AlwaysOnTop = true
bb.StudsOffset = Vector3.new(0, 4, 0); bb.Adornee = part; bb.Parent = espGui
local l = Instance.new("TextLabel", bb); l.Size = UDim2.new(1, 0, 1, 0); l.BackgroundTransparency = 1
l.TextColor3 = Color3.fromRGB(255, 225, 90); l.TextStrokeTransparency = 0.4; l.Font = Enum.Font.GothamBold; l.TextSize = 12
espNesne[o] = { hl = hl, bb = bb, lbl = l, ad = d }
end
end
local n = espNesne[o]
if n and mr then
local ok, m = pcall(function() return (konum(o) - mr.Position).Magnitude end)
if ok then n.lbl.Text = string.format("%s %dm", n.ad, math.floor(m)) end
end
end
for o, n in pairs(espNesne) do
if not canli[o] or not o.Parent then pcall(function() n.hl:Destroy(); n.bb:Destroy() end); espNesne[o] = nil end
end
end
task.spawn(function()
while scriptCalisiyor do task.wait(0.7); pcall(espGuncelle) end
end)
task.spawn(function()
local sonPos, sonT = nil, 0
while scriptCalisiyor do
task.wait(0.4)
if ayarlar.eventYuru then
pcall(function()
local c = player.Character
local hum = c and c:FindFirstChildOfClass("Humanoid"); local mr = eBenimRoot()
if not hum or not mr or hum.Health <= 0 then return end
local best, bm = nil, ayarlar.eventMenzil
for _, e in ipairs(etkinlikler()) do
local ok, p = pcall(konum, e.obj)
if ok then
local m = (p - mr.Position).Magnitude
if m < bm then best, bm = p, m end
end
end
if not best then eventDurum("Yuru: event objesi yok"); return end
hum:MoveTo(best)
eventDurum(string.format("Yuruyor: %dm", math.floor(bm)))
if os.clock() - sonT > 1.2 then
if sonPos and (mr.Position - sonPos).Magnitude < 1 then hum.Jump = true end
sonPos = mr.Position; sonT = os.clock()
end
end)
end
end
end)
local boltAtiliyor = false
local function boltAt()
if boltAtiliyor then return end
if not (packets and packets.VoodooSpell and gameUtil and gameUtil.Data and itemData) then bildir("Bolt: oyun verisi yok", "hata"); return end
local sp = gameUtil.Data.spell
if sp ~= "Energy Bolt" then bildir("Bolt: secili buyu Energy Bolt degil", "hata"); return end
local maliyet = (itemData[sp] and itemData[sp].voodooCost) or 30
local adet = math.min(3, math.floor((gameUtil.Data.voodoo or 0) / maliyet))
if adet < 1 then bildir("Bolt: voodoo yetersiz", "hata"); return end
boltAtiliyor = true
task.spawn(function()
for i = 1, adet do
pcall(function()
local mr = eBenimRoot(); if not mr then return end
local p = enYakinDusman(ayarlar.boltMenzil)
local r = p and p.Character and p.Character:FindFirstChild("HumanoidRootPart")
if not r then return end
local ping = 0
pcall(function() ping = player:GetNetworkPing() end)
local v = r.AssemblyLinearVelocity
local hedef = r.Position + Vector3.new(v.X, 0, v.Z) * math.clamp(ping + 0.1, 0, 0.4)
local yon = hedef - mr.Position
if yon.Magnitude < 0.5 then return end
packets.VoodooSpell.send({ targetPos = hedef, aimDirection = yon.Unit })
end)
if i < adet then task.wait(ayarlar.boltAralik) end
end
boltAtiliyor = false
end)
end
local boltHolder = Instance.new("Frame", pages.Combat)
boltHolder.Size = UDim2.new(0.49, 0, 0, 26); boltHolder.Position = UDim2.new(0.51, 0, 0, 162)
boltHolder.BackgroundColor3 = TEMA.ustBar
Instance.new("UICorner", boltHolder).CornerRadius = UDim.new(0, 5)
local boltLbl = Instance.new("TextLabel", boltHolder)
boltLbl.Size = UDim2.new(0.56, 0, 1, 0); boltLbl.Position = UDim2.new(0, 6, 0, 0); boltLbl.BackgroundTransparency = 1
boltLbl.Text = "Bolt Tus:"; boltLbl.TextColor3 = TEMA.altYazi; boltLbl.Font = Enum.Font.Code; boltLbl.TextSize = 11
boltLbl.TextXAlignment = Enum.TextXAlignment.Left
local boltBtn = Instance.new("TextButton", boltHolder)
boltBtn.Size = UDim2.new(0.40, 0, 0, 20); boltBtn.Position = UDim2.new(0.58, 0, 0, 3)
boltBtn.BackgroundColor3 = TEMA.vurgu; boltBtn.Text = ayarlar.boltTusu.Name; boltBtn.TextColor3 = Color3.new(1, 1, 1)
boltBtn.Font = Enum.Font.Code; boltBtn.TextSize = 11
Instance.new("UICorner", boltBtn).CornerRadius = UDim.new(0, 4)
table.insert(uiSenkron, function() boltBtn.Text = ayarlar.boltTusu.Name end)
local boltTusBekleniyor = false
boltBtn.MouseButton1Click:Connect(function()
boltTusBekleniyor = true; boltBtn.Text = "BAS..."; boltBtn.BackgroundColor3 = Color3.fromRGB(185, 125, 30)
end)
inputEkle(pages.Combat, 1, 194, "Bolt menzil:", "boltMenzil", false, 5, 200)
local boltConn = UserInputService.InputBegan:Connect(function(input, gpe)
if boltTusBekleniyor and input.UserInputType == Enum.UserInputType.Keyboard then
boltTusBekleniyor = false; ayarlar.boltTusu = input.KeyCode
boltBtn.Text = input.KeyCode.Name; boltBtn.BackgroundColor3 = TEMA.vurgu
bildir("Bolt tusu: " .. input.KeyCode.Name, "basari")
return
end
if gpe then return end
if input.KeyCode == ayarlar.boltTusu then boltAt() end
end)
table.insert(ekTemizle, function() boltConn:Disconnect() end)
local function yayYonu(hedefRoot)
local ch = player.Character; if not ch then return nil end
local arac = toolbar and itemData and itemData[toolbar.equippedName]
if not arac or arac.useType ~= "Draw" or not arac.velocityMagnitude then return nil end
local mermi = (toolbar.selectedProjectile and itemData[toolbar.selectedProjectile]) or {}
local v = arac.velocityMagnitude + (mermi.additionalVelocity or 0)
local g = 122.2 - (mermi.additionalGravity or 0)
if v <= 1 or g <= 0 then return nil end
local origin = (ch:GetPivot() * gameUtil.muzzleOffset).Position
local tp = hedefRoot.Position + Vector3.new(0, 0.5, 0)
local vel = hedefRoot.AssemblyLinearVelocity
local t, ang, d = 0, 0, Vector3.new(0, 0, -1)
for _ = 1, 4 do
local P = tp + vel * t
local dv = Vector3.new(P.X - origin.X, 0, P.Z - origin.Z)
local dist, h = dv.Magnitude, P.Y - origin.Y
if dist < 0.5 then return nil end
d = dv.Unit
local disc = v ^ 4 - g * (g * dist * dist + 2 * h * v * v)
if disc >= 0 then ang = math.atan2(v * v - math.sqrt(disc), g * dist) else ang = math.atan2(h, dist) end
t = dist / math.max(v * math.cos(ang), 1)
end
return d * math.cos(ang) + Vector3.new(0, math.sin(ang), 0)
end
pcall(function()
RunService:BindToRenderStep("BoogaYayAim", Enum.RenderPriority.Camera.Value + 1, function()
if not ayarlar.yayAim or not oyunFn or not oyunFn.activateHeld then return end
pcall(function()
local p = enYakinDusman(ayarlar.yayMenzil)
local r = p and p.Character and p.Character:FindFirstChild("HumanoidRootPart")
if not r then return end
local D = yayYonu(r)
if not D then return end
local cam = workspace.CurrentCamera
local S = UIS.TouchEnabled and Vector2.new(cam.ViewportSize.X / 2, cam.ViewportSize.Y / 2.5) or UIS:GetMouseLocation()
local ray = cam:ViewportPointToRay(S.X, S.Y)
local lv = cam.CFrame:VectorToObjectSpace(ray.Direction)
local R = CFrame.lookAt(Vector3.zero, D) * CFrame.lookAt(Vector3.zero, lv):Inverse()
cam.CFrame = CFrame.new(cam.CFrame.Position) * R
end)
end)
end)
toggleEkle(pages.Event, 1, 2, "EVENT ESP", "eventEsp", function() espGuncelle() end)
toggleEkle(pages.Event, 2, 2, "OTO YURU (EVENT)", "eventYuru")
inputEkle(pages.Event, 1, 34, "Yuru menzil:", "eventMenzil", false, 20, 3000)
toggleEkle(pages.Event, 1, 74, "YAY AIM", "yayAim")
inputEkle(pages.Event, 2, 74, "Yay menzil:", "yayMenzil", false, 10, 500)
table.insert(ekTemizle, function()
pcall(function() RunService:UnbindFromRenderStep("BoogaYayAim") end)
espTemizle(); pcall(function() espGui:Destroy() end)
end)
end
do
local RS = ReplicatedStorage
local CS = game:GetService("CollectionService")
local itemIDS
pcall(function() itemIDS = require(RS.Modules.data.itemIDS) end)
local durumL = Instance.new("TextLabel", pages.Farm)
durumL.Size = UDim2.new(1, 0, 0, 40); durumL.Position = UDim2.new(0, 0, 0, 142)
durumL.BackgroundTransparency = 1; durumL.TextColor3 = TEMA.altYazi
durumL.Font = Enum.Font.Code; durumL.TextSize = 10; durumL.TextWrapped = true
durumL.TextXAlignment = Enum.TextXAlignment.Left; durumL.TextYAlignment = Enum.TextYAlignment.Top
durumL.Text = "Ekim icin Hoe elde olmali. Tohum adi: secili yiyecek (Bloodfruit)."
local function durum(s) durumL.Text = s end
local function benimRoot() local c = player.Character; return c and c:FindFirstChild("HumanoidRootPart") end
local function benimMi(o)
local v
pcall(function() v = o:GetAttribute("owner") end)
if v == nil then pcall(function() v = o:GetAttribute("cropOwner") end) end
return v == player.UserId
end
local function pozisyon(o)
local p
pcall(function() p = o:GetPivot().Position end)
return p
end
local sonEkim, sonHasat = {}, {}
local ekilen, hasat = 0, 0
local function kutular()
local liste = {}
local dep = workspace:FindFirstChild("Deployables")
if not dep then return liste end
for _, m in ipairs(dep:GetChildren()) do
if m.Name == "Plant Box" and m:IsA("Model") and benimMi(m) and not m:FindFirstChild("Seed") then
table.insert(liste, m)
end
end
return liste
end
local function urunler()
local liste = {}
local f = workspace:FindFirstChild("Crops")
if not f then return liste end
for _, m in ipairs(f:GetChildren()) do
if benimMi(m) and m.Parent then table.insert(liste, m) end
end
return liste
end
task.spawn(function()
while scriptCalisiyor do
task.wait(0.9)
if ayarlar.ciftlikEkim then
pcall(function()
local mr = benimRoot(); if not mr then return end
local id = itemIDS and itemIDS[ayarlar.tohumAdi]
if not id then durum("Ekim: tohum adi gecersiz: " .. tostring(ayarlar.tohumAdi)); return end
local en, em = nil, ayarlar.ciftlikMenzil
for _, k in ipairs(kutular()) do
local p = pozisyon(k)
if p and (sonEkim[k] == nil or os.clock() - sonEkim[k] > 3) then
local m = (p - mr.Position).Magnitude
if m <= em then en, em = k, m end
end
end
if not en then return end
sonEkim[en] = os.clock()
packets.InteractStructure.send({ entityID = en:GetAttribute("EntityID"), itemID = id })
ekilen = ekilen + 1
durum(string.format("Ekim: %d gonderildi | hasat: %d", ekilen, hasat))
end)
end
end
end)
task.spawn(function()
while scriptCalisiyor do
task.wait(0.35)
if ayarlar.ciftlikHasat then
pcall(function()
local mr = benimRoot(); if not mr then return end
for _, u in ipairs(urunler()) do
local p = pozisyon(u)
if p and (p - mr.Position).Magnitude <= ayarlar.hasatMenzil
and (sonHasat[u] == nil or os.clock() - sonHasat[u] > 1.2) then
sonHasat[u] = os.clock()
local id = u:GetAttribute("EntityID")
if id then
packets.Pickup.send(id)
hasat = hasat + 1
durum(string.format("Hasat: %d gonderildi | ekim: %d | etiket Pickup: %s", hasat, ekilen, tostring(CS:HasTag(u, "Pickup"))))
end
break
end
end
end)
end
end
end)
task.spawn(function()
local sonPos, sonT = nil, 0
while scriptCalisiyor do
task.wait(0.4)
if ayarlar.ciftlikKos then
pcall(function()
local c = player.Character
local hum = c and c:FindFirstChildOfClass("Humanoid"); local mr = benimRoot()
if not hum or not mr or hum.Health <= 0 then return end
local en, em = nil, ayarlar.kosMenzil
for _, u in ipairs(urunler()) do
local p = pozisyon(u)
if p then
local m = (p - mr.Position).Magnitude
if m < em then en, em = p, m end
end
end
if not en then durum("Kos: buyumus urun yok"); return end
if em > 4 then
hum:MoveTo(en)
if os.clock() - sonT > 1.2 then
if sonPos and (mr.Position - sonPos).Magnitude < 1 then hum.Jump = true end
sonPos = mr.Position; sonT = os.clock()
end
end
end)
end
end
end)
toggleEkle(pages.Farm, 1, 2, "OTO EKIM", "ciftlikEkim")
toggleEkle(pages.Farm, 2, 2, "OTO HASAT", "ciftlikHasat")
toggleEkle(pages.Farm, 1, 34, "URUNE KOS", "ciftlikKos")
inputEkle(pages.Farm, 2, 34, "Tohum adi:", "tohumAdi", true)
inputEkle(pages.Farm, 1, 74, "Ekim menzil:", "ciftlikMenzil", false, 2, 40)
inputEkle(pages.Farm, 2, 74, "Hasat menzil:", "hasatMenzil", false, 2, 40)
inputEkle(pages.Farm, 1, 108, "Kos menzil:", "kosMenzil", false, 20, 3000)
end
local function configListesiniYenile()
for _, c in ipairs(cfgListScroll:GetChildren()) do if c:IsA("Frame") then c:Destroy() end end
if not dosyaDestegi then return end
local aktifAuto = autoLoadOku(); local dosyalar = listfiles(CONFIG_KLASOR); table.sort(dosyalar)
for _, yol in ipairs(dosyalar) do
local dosyaAdi = yol:match("([^/\\]+)%.json$")
if dosyaAdi then
local row = Instance.new("Frame", cfgListScroll); row.Name = dosyaAdi; row.Size = UDim2.new(1, -8, 0, 24); row.BackgroundColor3 = TEMA.eleman
Instance.new("UICorner", row).CornerRadius = UDim.new(0, 5)
local lbl = Instance.new("TextLabel", row); lbl.Size = UDim2.new(0.50, 0, 1, 0); lbl.Position = UDim2.new(0, 8, 0, 0); lbl.BackgroundTransparency = 1
lbl.Text = dosyaAdi; lbl.TextColor3 = TEMA.yazi; lbl.Font = Enum.Font.Code; lbl.TextSize = 11; lbl.TextXAlignment = Enum.TextXAlignment.Left
local loadB = Instance.new("TextButton", row); loadB.Size = UDim2.new(0.16, 0, 0, 18); loadB.Position = UDim2.new(0.54, 0, 0, 3)
loadB.BackgroundColor3 = TEMA.vurgu; loadB.Text = "YUKLE"; loadB.TextColor3 = Color3.new(1, 1, 1); loadB.Font = Enum.Font.Code; loadB.TextSize = 10
Instance.new("UICorner", loadB).CornerRadius = UDim.new(0, 4)
loadB.MouseButton1Click:Connect(function() configYukle(dosyaAdi) end)
local autoB = Instance.new("TextButton", row); autoB.Size = UDim2.new(0.16, 0, 0, 18); autoB.Position = UDim2.new(0.72, 0, 0, 3)
autoB.BackgroundColor3 = (aktifAuto == dosyaAdi) and TEMA.acik or TEMA.elemanAktif; autoB.Text = "AUTO"; autoB.TextColor3 = Color3.new(1, 1, 1)
autoB.Font = Enum.Font.Code; autoB.TextSize = 10
Instance.new("UICorner", autoB).CornerRadius = UDim.new(0, 4)
autoB.MouseButton1Click:Connect(function()
if autoLoadOku() == dosyaAdi then writefile(AUTOLOAD_DOSYA, "") else writefile(AUTOLOAD_DOSYA, dosyaAdi) end
configListesiniYenile()
end)
local delB = Instance.new("TextButton", row); delB.Size = UDim2.new(0.08, 0, 0, 18); delB.Position = UDim2.new(0.90, 0, 0, 3)
delB.BackgroundColor3 = TEMA.kapali; delB.Text = "X"; delB.TextColor3 = Color3.new(1, 1, 1); delB.Font = Enum.Font.Code; delB.TextSize = 10
Instance.new("UICorner", delB).CornerRadius = UDim.new(0, 4)
delB.MouseButton1Click:Connect(function()
if delfile then delfile(yol) end
if autoLoadOku() == dosyaAdi then writefile(AUTOLOAD_DOSYA, "") end
configListesiniYenile()
end)
end
end
end
cfgSaveBtn.MouseButton1Click:Connect(function()
if not dosyaDestegi then return end
local ad = cfgBox.Text:gsub("[^%w_%-]", ""); if ad == "" then return end
local kayitAyar = {}
for k, v in pairs(ayarlar) do
if k == "eatTusu" or k == "pitchTusu" or k == "boltTusu" then kayitAyar[k] = v.Name
elseif k == "pathAktif" or k == "autoClickAktif" or k == "killauraAktif" or k == "autoPitch" or k == "marketSniper" or k == "eventYuru" or k == "yayAim" or k == "ciftlikEkim" or k == "ciftlikHasat" or k == "ciftlikKos" then kayitAyar[k] = false
elseif k ~= "guiTusu" then kayitAyar[k] = v end
end
writefile(CONFIG_KLASOR .. "/" .. ad .. ".json", HttpService:JSONEncode({ ayarlar = kayitAyar, seciliItemler = seciliItemler, pathNoktalari = pathNoktalari }))
cfgBox.Text = ""; configListesiniYenile()
end)
sekmeSec("Eat")
configListesiniYenile()
local baslangicAuto = autoLoadOku()
if baslangicAuto ~= "" then configYukle(baslangicAuto) end
local conn1 = UserInputService.InputBegan:Connect(function(input, gpe)
if tusBekleniyor and input.UserInputType == Enum.UserInputType.Keyboard then
tusBekleniyor = false; ayarlar.eatTusu = input.KeyCode; keyBtn.Text = input.KeyCode.Name; keyBtn.BackgroundColor3 = TEMA.vurgu; return
end
if gpe then return end
if input.KeyCode == ayarlar.guiTusu then guiDegistir()
elseif input.KeyCode == ayarlar.eatTusu then tusBasili = true end
end)
local conn2 = UserInputService.InputEnded:Connect(function(input)
if input.KeyCode == ayarlar.eatTusu then tusBasili = false end
end)
task.spawn(function()
while scriptCalisiyor do
if ayarlar.pathAktif and #pathNoktalari > 0 then
for _, p in ipairs(pathNoktalari) do
if not ayarlar.pathAktif or not scriptCalisiyor then break end
local hedef = Vector3.new(p.x, p.y, p.z); local sure = 0; local sonPos = nil; local takilmaSayac = 0
while ayarlar.pathAktif and scriptCalisiyor and sure < 20 do
local char = player.Character; local hum = char and char:FindFirstChildOfClass("Humanoid"); local hrp = char and char:FindFirstChild("HumanoidRootPart")
if not hum or not hrp or hum.Health <= 0 then break end
local yatayFark = Vector3.new(hedef.X - hrp.Position.X, 0, hedef.Z - hrp.Position.Z)
if yatayFark.Magnitude <= 3.5 then hum:MoveTo(hrp.Position); break end
hum:MoveTo(hedef)
if sonPos and (hrp.Position - sonPos).Magnitude < 0.25 then
takilmaSayac = takilmaSayac + 0.1
if takilmaSayac >= 0.4 then hum.Jump = true; takilmaSayac = 0 end
else takilmaSayac = 0 end
sonPos = hrp.Position; task.wait(0.1); sure = sure + 0.1
end
local bekle = 0
while ayarlar.pathAktif and scriptCalisiyor and bekle < ayarlar.pathBekleme do task.wait(0.1); bekle = bekle + 0.1 end
end
else task.wait(0.2) end
end
end)
task.spawn(function()
while scriptCalisiyor do
if ayarlar.autoClickAktif then
local cam = workspace.CurrentCamera
if cam then
local cx = cam.ViewportSize.X / 2; local cy = cam.ViewportSize.Y / 2
pcall(function()
VirtualInputManager:SendMouseButtonEvent(cx, cy, 0, true, game, 0)
task.wait(0.02)
VirtualInputManager:SendMouseButtonEvent(cx, cy, 0, false, game, 0)
end)
elseif mouse1click then mouse1click() end
task.wait(0.1)
else task.wait(0.2) end
end
end)
local eatBirikim, pickupSayac, espTaramaSayac = 0, 0, 0
local conn3 = RunService.Heartbeat:Connect(function(dt)
local char = player.Character; local hum = char and char:FindFirstChildOfClass("Humanoid"); local hrp = char and char:FindFirstChild("HumanoidRootPart")
if hum and hum.Health > 0 then
local canYuzdesi = (hum.Health / hum.MaxHealth) * 100
local canLazim = ayarlar.eatAktif and (canYuzdesi < ayarlar.canEsigi)
local aclikLazim = ayarlar.hungerAktif and (guncelAclik < ayarlar.hungerEsigi)
if tusBasili or canLazim or aclikLazim then
local guncelSlot = slotBul(ayarlar.itemAdi)
if guncelSlot then
eatBirikim = eatBirikim + (dt * ayarlar.cps)
local atis = math.floor(eatBirikim)
if atis > 0 then
eatBirikim = eatBirikim - atis
for i = 1, atis do packets.UseBagItem.send(guncelSlot) end
end
end
else eatBirikim = 0 end
else eatBirikim = 0 end
if ayarlar.pickupAktif and hrp then
pickupSayac = pickupSayac + dt
if pickupSayac >= ayarlar.pickupGecikme then
pickupSayac = 0; local items = workspace:FindFirstChild("Items")
if items then
local pos = hrp.Position
for _, item in ipairs(items:GetChildren()) do
local id = item:GetAttribute("EntityID") or item:GetAttribute("entityID")
if id and (ayarlar.tumunuAl or seciliItemler[item.Name:lower()]) then
local part = item:IsA("BasePart") and item or item:FindFirstChildWhichIsA("BasePart")
if part and (part.Position - pos).Magnitude <= ayarlar.pickupMesafe then
packets.Pickup.send(id)
if ayarlar.yavasMod then break end
end
end
end
end
end
end
if ayarlar.espMaden or ayarlar.espGod or ayarlar.espBoss or ayarlar.espOyuncu then
espTaramaSayac = espTaramaSayac + dt
if espTaramaSayac >= 1.5 then espTaramaSayac = 0; espGuncelle() end
if hrp then
local pos = hrp.Position
for _, veri in pairs(aktifESP) do
if veri.part and veri.part.Parent and veri.gui and veri.gui.Parent then
local etiket = veri.gui:FindFirstChild("Etiket")
if etiket then
local mesafe = math.floor((veri.part.Position - pos).Magnitude)
etiket.Text = veri.ad .. " [" .. math.floor(mesafe * 0.28) .. "m]"
end
end
end
end
end
end)
_G.BoogaHubTemizle = function()
scriptCalisiyor = false
if conn1 then conn1:Disconnect() end
if conn2 then conn2:Disconnect() end
if conn3 then conn3:Disconnect() end
for _, fn in ipairs(ekHooks) do pcall(fn) end
if markerKlasor then markerKlasor:Destroy() end
espTemizleHepsi()
end
