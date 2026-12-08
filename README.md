--!nocheck
--=============================================================
--  ZAYVENN HUB  |  UPDATE V10 FREE  |  200+ funções
--=============================================================
if getgenv then getgenv().ZayvennVersion = "V10" end

local Players=game:GetService("Players") local RunService=game:GetService("RunService")
local UIS=game:GetService("UserInputService") local Lighting=game:GetService("Lighting")
local Tween=game:GetService("TweenService") local VU=game:GetService("VirtualUser")
local TS=game:GetService("TeleportService") local HttpS=game:GetService("HttpService")
local SS=game:GetService("SoundService") local CoreGui=game:GetService("CoreGui")
local LP=Players.LocalPlayer local Cam=workspace.CurrentCamera

local PARENT=CoreGui
pcall(function() if gethui then PARENT=gethui() end end)
if PARENT:FindFirstChild("ZayvennUltra") then PARENT.ZayvennUltra:Destroy() end

local HAS_FILE=(writefile~=nil and readfile~=nil) local HAS_CLIP=(setclipboard~=nil)
local HAS_DRAW=(Drawing~=nil) local HAS_FPS=(setfpscap~=nil)
local HAS_TOUCH=(firetouchinterest~=nil) local HAS_SET=(settings~=nil)

local F={
 esp=false,box=true,names=true,hpbar=true,hpnum=true,espLocal=false,tracers=false,
 espColor="Roxo",espTextSize=12,chams=75,espDead=true,espTool=true,espTarget=true,espGlow=false,
 aim=false,fov=150,smooth=20,aimPart="Head",lockMode="Total",sticky=true,autoFire=false,
 aimPredict=false,aimIgnoreDead=true,fovColor="Roxo",fovThick=1.5,
 hitbox=false,hitboxSize=6,hitboxPart="Both",hitboxTransp=0.8,hitboxColor="Roxo",hitboxMat="ForceField",
 speed=false,speedVal=60,sprintAuto=false,jump=false,jumpVal=120,
 fly=false,flySpeed=70,noclip=false,infJump=false,autojump=false,bunnyhop=false,
 autoTp=false,tpTarget="",antiVoid=false,autoRespawn=false,antiFling=false,lockCam=false,lookTarget=false,
 fullbright=false,nofog=false,noblur=false,timeVal=14,camFov=70,grav=196,
 shadows=true,bloom=true,exposure=0,saturation=0,contrast=0,fogFar=1000,
 hideAcc=false,hideOthersAcc=false,hideBody=false,nosound=false,xray=false,trail=false,
 hideFar=false,hideFarDist=250,noSky=false,noAnim=false,hideGameHud=false,
 crosshair=true,crossStyle="Cruz",crossColor="Roxo",crossSize=14,crossThick=1.5,rainbow=false,
 vignette=true,scanlines=false,coords=false,stats=true,watermark=true,fpsgraph=false,playercount=true,
 targetHud=true,arrowTarget=true,memShow=false,partsShow=false,
 antiAfk=true,autoRejoin=false,autoExec=true,autoSave=true,silent=false,alertJoin=true,
 killAura=false,auraRange=12,auraDelay=0.15,clicker=false,clickerCps=10,hitmarker=true,
 freezeMe=false,frozen=nil,quality=21,fpsCap=60,antilag=false,
 freecam=false,charScale=100,platform=false,collect=false,firstPerson=false,
}
local oldBright,oldFog,oldAmb,oldOut,oldShadow=Lighting.Brightness,Lighting.FogEnd,Lighting.Ambient,Lighting.OutdoorAmbient,Lighting.GlobalShadows
local deaths,w1,w2,w3,w4,w5=0,nil,nil,nil,nil,nil
local logLines={}

local FILE="ZayvennHub/settings.json"
local function saveCfg()
 if not F.autoSave or not HAS_FILE then return end
 pcall(function()
  if isfolder and makefolder and not isfolder("ZayvennHub") then makefolder("ZayvennHub") end
  writefile(FILE,HttpS:JSONEncode(F))
 end)
end
local function loadCfg()
 if not HAS_FILE then return end
 local ok,d=pcall(function() if isfile(FILE) then return HttpS:JSONDecode(readfile(FILE)) end end)
 if ok and type(d)=="table" then for k,v in pairs(d) do if F[k]~=nil then F[k]=v end end end
end
loadCfg()
local sTmr=false
local function requestSave()
 if sTmr then return end
 sTmr=true task.delay(1.5,function() sTmr=false saveCfg() end)
end

local ACCENT=Color3.fromRGB(168,110,255) local ACCENT2=Color3.fromRGB(120,70,220)
local ACCENT3=Color3.fromRGB(210,160,255) local BG=Color3.fromRGB(20,17,30)
local CARD=Color3.fromRGB(33,28,46) local ELEM=Color3.fromRGB(45,38,62)
local LINE=Color3.fromRGB(62,52,86) local TEXT=Color3.fromRGB(240,238,248)
local MUTED=Color3.fromRGB(150,142,175)

local function create(c,p,par) local o=Instance.new(c) for k,v in pairs(p) do o[k]=v end o.Parent=par return o end
local function corner(o,r) create("UICorner",{CornerRadius=UDim.new(0,r)},o) end
local function stroke(o,c,t,tr) return create("UIStroke",{Color=c or LINE,Thickness=t or 1,Transparency=tr or 0},o) end
local function isDown(i) return i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch end

local gui=create("ScreenGui",{Name="ZayvennUltra",ResetOnSpawn=false,IgnoreGuiInset=true,DisplayOrder=999,ZIndexBehavior=Enum.ZIndexBehavior.Sibling},PARENT)

local function toast(msg)
 if F.silent then return end
 local t=create("TextLabel",{Size=UDim2.fromOffset(200,26),Position=UDim2.new(0.5,-100,0,16),BackgroundColor3=ELEM,
  Text=msg,TextColor3=TEXT,Font=Enum.Font.GothamBold,TextSize=10,BorderSizePixel=0,ZIndex=60,TextTransparency=1,BackgroundTransparency=1},gui)
 corner(t,8) stroke(t,ACCENT,1.5,0)
 Tween:Create(t,TweenInfo.new(.18),{TextTransparency=0,BackgroundTransparency=0}):Play()
 task.delay(1.3,function()
  Tween:Create(t,TweenInfo.new(.3),{TextTransparency=1,BackgroundTransparency=1}):Play()
  task.wait(.35) if t then t:Destroy() end
 end)
end
local function log(txt) table.insert(logLines,os.date("%H:%M").." "..txt) if #logLines>40 then table.remove(logLines,1) end end

local root=create("Frame",{Size=UDim2.fromOffset(340,470),Position=UDim2.new(0.5,0,0.5,0),AnchorPoint=Vector2.new(0.5,0.5),
 BackgroundColor3=BG,BorderSizePixel=0,ZIndex=2,Visible=false,ClipsDescendants=true},gui)
corner(root,14) stroke(root,ACCENT,1,0.5)
local scale=create("UIScale",{Scale=1},root)

local head=create("Frame",{Size=UDim2.new(1,0,0,50),BackgroundColor3=Color3.fromRGB(26,22,38),BorderSizePixel=0},root)
corner(head,14)
local shimmer=create("Frame",{Size=UDim2.fromOffset(60,200),Position=UDim2.new(0,-80,0,-70),Rotation=22,
 BackgroundColor3=ACCENT3,BackgroundTransparency=0.88,BorderSizePixel=0,ZIndex=3},head)
task.spawn(function()
 while shimmer.Parent do
  shimmer.Position=UDim2.new(0,-80,0,-70)
  Tween:Create(shimmer,TweenInfo.new(2.2,Enum.EasingStyle.Linear),{Position=UDim2.new(1,80,0,-70)}):Play()
  task.wait(2.6)
 end
end)

local logoBox=create("Frame",{Size=UDim2.fromOffset(30,30),Position=UDim2.new(0,12,0.5,-15),BackgroundColor3=ACCENT2},head)
corner(logoBox,8)
create("TextLabel",{Size=UDim2.fromScale(1,1),BackgroundTransparency=1,Text="Z",TextColor3=TEXT,Font=Enum.Font.GothamBlack,TextSize=15},logoBox)
create("TextLabel",{Size=UDim2.fromOffset(150,16),Position=UDim2.new(0,50,0,8),BackgroundTransparency=1,Text="ZAYVENN HUB",
 TextXAlignment=Enum.TextXAlignment.Left,TextColor3=TEXT,Font=Enum.Font.GothamBold,TextSize=13},head)
local badge=create("Frame",{Size=UDim2.fromOffset(96,14),Position=UDim2.new(0,50,0,25),BackgroundColor3=ACCENT2,BorderSizePixel=0},head)
corner(badge,4)
local badgeGrad=create("UIGradient",{Rotation=0,Color=ColorSequence.new(ACCENT,Color3.fromRGB(255,140,255))},badge)
create("TextLabel",{Size=UDim2.fromScale(1,1),BackgroundTransparency=1,Text="UPDATE V10 FREE",TextColor3=TEXT,Font=Enum.Font.GothamBold,TextSize=8},badge)
task.spawn(function()
 while badge.Parent do
  Tween:Create(badgeGrad,TweenInfo.new(1.6),{Rotation=180}):Play() task.wait(1.6)
  Tween:Create(badgeGrad,TweenInfo.new(1.6),{Rotation=360}):Play() task.wait(1.6)
  badgeGrad.Rotation=0
 end
end)

local searchBox=create("TextBox",{Size=UDim2.new(1,-250,0,30),Position=UDim2.new(0,170,0.5,-15),BackgroundColor3=ELEM,
 Text="",PlaceholderText="Buscar...",PlaceholderColor3=MUTED,TextColor3=TEXT,Font=Enum.Font.GothamMedium,
 TextSize=11,BorderSizePixel=0,TextXAlignment=Enum.TextXAlignment.Left,ClearTextOnFocus=false},head)
corner(searchBox,8) stroke(searchBox,LINE,1,0.3)
create("UIPadding",{PaddingLeft=UDim.new(0,8)},searchBox)
local minBtn=create("TextButton",{Size=UDim2.fromOffset(26,26),Position=UDim2.new(1,-62,0.5,-13),BackgroundColor3=ELEM,
 Text="-",TextColor3=TEXT,Font=Enum.Font.GothamBold,TextSize=14,BorderSizePixel=0},head)
corner(minBtn,7)
local closeBtn=create("TextButton",{Size=UDim2.fromOffset(26,26),Position=UDim2.new(1,-32,0.5,-13),BackgroundColor3=ACCENT2,
 Text="X",TextColor3=TEXT,Font=Enum.Font.GothamBold,TextSize=12,BorderSizePixel=0},head)
corner(closeBtn,7)

local drag,dStart,sPos
head.InputBegan:Connect(function(i) if isDown(i) then drag,dStart,sPos=true,i.Position,root.Position end end)
UIS.InputChanged:Connect(function(i)
 if drag and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then
  local d=i.Position-dStart
  root.Position=UDim2.new(sPos.X.Scale,sPos.X.Offset+d.X,sPos.Y.Scale,sPos.Y.Offset+d.Y)
 end
end)
UIS.InputEnded:Connect(function(i) if isDown(i) then drag=false end end)

local side=create("Frame",{Size=UDim2.new(0,104,1,-96),Position=UDim2.new(0,10,0,58),BackgroundColor3=CARD,BorderSizePixel=0},root)
corner(side,10) stroke(side,LINE,1,0.4)
create("UIListLayout",{Padding=UDim.new(0,3),SortOrder=Enum.SortOrder.LayoutOrder},side)
create("UIPadding",{PaddingTop=UDim.new(0,8),PaddingLeft=UDim.new(0,5),PaddingRight=UDim.new(0,5)},side)
create("TextLabel",{Size=UDim2.new(1,0,0,14),BackgroundTransparency=1,Text="MENU",TextXAlignment=Enum.TextXAlignment.Left,
 TextColor3=MUTED,Font=Enum.Font.GothamBold,TextSize=8,LayoutOrder=0},side)

local userCard=create("Frame",{Size=UDim2.new(1,-20,0,40),Position=UDim2.new(0,10,1,-52),BackgroundColor3=CARD,BorderSizePixel=0},root)
corner(userCard,8)
local av=create("ImageLabel",{Size=UDim2.fromOffset(26,26),Position=UDim2.new(0,6,0.5,-13),BackgroundColor3=ACCENT2,BorderSizePixel=0,Image=""},userCard)
corner(av,7)
create("TextLabel",{Size=UDim2.new(1,-40,0,13),Position=UDim2.new(0,38,0,6),BackgroundTransparency=1,Text=LP.DisplayName,
 TextXAlignment=Enum.TextXAlignment.Left,TextColor3=TEXT,Font=Enum.Font.GothamBold,TextSize=9,TextTruncate=Enum.TextTruncate.AtEnd},userCard)
create("TextLabel",{Size=UDim2.new(1,-40,0,12),Position=UDim2.new(0,38,0,19),BackgroundTransparency=1,Text="@"..LP.Name,
 TextXAlignment=Enum.TextXAlignment.Left,TextColor3=MUTED,Font=Enum.Font.GothamMedium,TextSize=8,TextTruncate=Enum.TextTruncate.AtEnd},userCard)
create("TextLabel",{Size=UDim2.new(1,-20,0,12),Position=UDim2.new(0,10,1,-14),BackgroundTransparency=1,Text="v10 free",
 TextXAlignment=Enum.TextXAlignment.Left,TextColor3=MUTED,Font=Enum.Font.GothamMedium,TextSize=8},root)
pcall(function()
 local url=Players:GetUserThumbnailAsync(LP.UserId,Enum.ThumbnailType.HeadShot,Enum.ThumbnailSize.Size100x100)
 if url then av.Image=url end
end)

local content=create("Frame",{Size=UDim2.new(1,-126,1,-66),Position=UDim2.new(0,120,0,58),BackgroundTransparency=1},root)
local pages,activeTab,cardReg={},nil,{}
local switchTab

local function makeTab(name,icon,ord)
 local btn=create("TextButton",{Size=UDim2.new(1,0,0,30),BackgroundColor3=CARD,Text="",AutoButtonColor=false,BorderSizePixel=0,LayoutOrder=ord},side)
 corner(btn,7)
 local ind=create("Frame",{Size=UDim2.new(0,3,0,14),Position=UDim2.new(0,0,0.5,0),AnchorPoint=Vector2.new(0,0.5),
  BackgroundColor3=ACCENT,BorderSizePixel=0,Visible=false},btn)
 corner(ind,2)
 create("TextLabel",{Size=UDim2.new(0,16,1,0),Position=UDim2.new(0,8,0,0),BackgroundTransparency=1,Text=icon,
  TextColor3=MUTED,Font=Enum.Font.GothamBold,TextSize=11},btn)
 create("TextLabel",{Size=UDim2.new(1,-28,1,0),Position=UDim2.new(0,26,0,0),BackgroundTransparency=1,Text=name,
  TextXAlignment=Enum.TextXAlignment.Left,TextColor3=MUTED,Font=Enum.Font.GothamMedium,TextSize=10},btn)
 local sc=create("ScrollingFrame",{Size=UDim2.fromScale(1,1),BackgroundTransparency=1,BorderSizePixel=0,ScrollBarThickness=4,
  CanvasSize=UDim2.new(0,0,0,0),AutomaticCanvasSize=Enum.AutomaticSize.Y,ScrollBarImageColor3=ACCENT,Visible=false},content)
 create("UIListLayout",{Padding=UDim.new(0,5),SortOrder=Enum.SortOrder.LayoutOrder},sc)
 pages[name]=sc
 btn.MouseButton1Click:Connect(function() switchTab(name) end)
 return sc
end

switchTab=function(name)
 for n,p in pairs(pages) do p.Visible=(n==name) end
 for _,c in ipairs(side:GetChildren()) do
  if c:IsA("TextButton") then
   local match=false
   for _,t in ipairs(c:GetChildren()) do if t:IsA("TextLabel") and t.Text==name then match=true end end
   local ind=c:FindFirstChildOfClass("Frame") if ind then ind.Visible=match end
   for _,t in ipairs(c:GetChildren()) do if t:IsA("TextLabel") and t.TextSize==10 then t.TextColor3=match and TEXT or MUTED end end
   Tween:Create(c,TweenInfo.new(.12),{BackgroundColor3=match and ACCENT2 or CARD}):Play()
  end
 end
 activeTab=name
end

local ord=0
local function nO() ord+=1 return ord end
local function safe(fn)
 return function(...)
  local ok,e=pcall(fn,...)
  if not ok then warn("[ZAYVENN] "..tostring(e)) toast("erro: "..tostring(e):sub(1,26)) end
 end
end

local function ripple(c,x,y)
 local r=create("Frame",{Size=UDim2.fromOffset(6,6),Position=UDim2.new(0,x-3,0,y-3),BackgroundColor3=ACCENT3,
  BackgroundTransparency=0.6,BorderSizePixel=0,ZIndex=8},c)
 corner(r,999)
 Tween:Create(r,TweenInfo.new(.45),{Size=UDim2.fromOffset(170,170),BackgroundTransparency=1}):Play()
 task.delay(.5,function() if r then r:Destroy() end end)
end

local function section(p,text)
 create("TextLabel",{Size=UDim2.new(1,0,0,16),BackgroundTransparency=1,Text=text:upper(),
  TextXAlignment=Enum.TextXAlignment.Left,TextColor3=ACCENT3,Font=Enum.Font.GothamBold,TextSize=9,LayoutOrder=nO()},p)
end

local function card(p,title,sub,icon)
 local c=create("Frame",{Size=UDim2.new(1,0,0,52),BackgroundColor3=CARD,BorderSizePixel=0,LayoutOrder=nO()},p)
 corner(c,9) local st=stroke(c,LINE,1,0.55)
 local ib=create("Frame",{Size=UDim2.fromOffset(30,30),Position=UDim2.new(0,8,0.5,-15),BackgroundColor3=ELEM},c)
 corner(ib,8)
 create("TextLabel",{Size=UDim2.fromScale(1,1),BackgroundTransparency=1,Text=icon,TextColor3=ACCENT,Font=Enum.Font.GothamBold,TextSize=13},ib)
 create("TextLabel",{Size=UDim2.new(1,-118,0,14),Position=UDim2.new(0,46,0,9),BackgroundTransparency=1,Text=title,
  TextXAlignment=Enum.TextXAlignment.Left,TextColor3=TEXT,Font=Enum.Font.GothamBold,TextSize=11,TextTruncate=Enum.TextTruncate.AtEnd},c)
 create("TextLabel",{Size=UDim2.new(1,-118,0,13),Position=UDim2.new(0,46,0,24),BackgroundTransparency=1,Text=sub,
  TextXAlignment=Enum.TextXAlignment.Left,TextColor3=MUTED,Font=Enum.Font.GothamMedium,TextSize=9,TextTruncate=Enum.TextTruncate.AtEnd},c)
 table.insert(cardReg,{title=title,sub=sub,page=activeTab,obj=c})
 c.MouseEnter:Connect(function()
  Tween:Create(c,TweenInfo.new(.12),{BackgroundColor3=ELEM}):Play()
  Tween:Create(st,TweenInfo.new(.12),{Color=ACCENT,Transparency=0.2}):Play()
 end)
 c.MouseLeave:Connect(function()
  Tween:Create(c,TweenInfo.new(.12),{BackgroundColor3=CARD}):Play()
  Tween:Create(st,TweenInfo.new(.12),{Color=LINE,Transparency=0.55}):Play()
 end)
 return c
end

local function tg(p,title,sub,icon,key,cb)
 local c=card(p,title,sub,icon)
 local dot=create("Frame",{Size=UDim2.new(0,32,0,16),Position=UDim2.new(1,-40,0.5,0),AnchorPoint=Vector2.new(0,0.5),
  BackgroundColor3=Color3.fromRGB(58,50,80),BorderSizePixel=0},c)
 corner(dot,9)
 local knob=create("Frame",{Size=UDim2.new(0,12,0,12),Position=UDim2.new(0,2,0.5,0),AnchorPoint=Vector2.new(0,0.5),
  BackgroundColor3=Color3.new(1,1,1),BorderSizePixel=0},dot)
 corner(knob,7)
 local btn=create("TextButton",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,Text=""},c)
 local function render(v)
  Tween:Create(dot,TweenInfo.new(.15),{BackgroundColor3=v and ACCENT or Color3.fromRGB(58,50,80)}):Play()
  Tween:Create(knob,TweenInfo.new(.15),{Position=v and UDim2.new(1,-14,0.5,0) or UDim2.new(0,2,0.5,0)}):Play()
 end
 render(F[key])
 btn.MouseButton1Click:Connect(safe(function()
  F[key]=not F[key] render(F[key])
  if cb then cb(F[key]) end
  requestSave()
 end))
 return c
end

local function sl(p,title,sub,icon,key,min,max,cb)
 local c=card(p,title,sub,icon)
 local val=create("TextLabel",{Size=UDim2.fromOffset(34,14),Position=UDim2.new(1,-76,0,9),BackgroundTransparency=1,
  Text=tostring(F[key]),TextColor3=ACCENT,Font=Enum.Font.GothamBold,TextSize=10,TextXAlignment=Enum.TextXAlignment.Right},c)
 local bar=create("Frame",{Size=UDim2.new(0,86,0,10),Position=UDim2.new(1,-96,0,30),BackgroundColor3=Color3.fromRGB(55,46,76),BorderSizePixel=0},c)
 corner(bar,5)
 local fill=create("Frame",{Size=UDim2.new((F[key]-min)/(max-min),0,1,0),BackgroundColor3=ACCENT,BorderSizePixel=0},bar)
 corner(fill,5)
 local function set(v)
  v=math.clamp(math.floor(v+0.5),min,max)
  F[key]=v
  fill.Size=UDim2.new((v-min)/(max-min),0,1,0)
  val.Text=tostring(v)
  if cb then pcall(cb,v) end
  requestSave()
 end
 local function fromX(x) set(min+math.clamp((x-bar.AbsolutePosition.X)/bar.AbsoluteSize.X,0,1)*(max-min)) end
 local held=false
 bar.InputBegan:Connect(function(i) if isDown(i) then held=true fromX(i.Position.X) end end)
 local function move(i)
  if held and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then fromX(i.Position.X) end
 end
 bar.InputChanged:Connect(move) UIS.InputChanged:Connect(move)
 UIS.InputEnded:Connect(function(i) if isDown(i) then held=false end end)
 return c
end

local function ac(p,title,sub,icon,cb)
 local c=card(p,title,sub,icon)
 create("TextLabel",{Size=UDim2.fromOffset(16,16),Position=UDim2.new(1,-30,0.5,-8),BackgroundTransparency=1,
  Text=">",TextColor3=MUTED,Font=Enum.Font.GothamBold,TextSize=13},c)
 local btn=create("TextButton",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,Text=""},c)
 btn.MouseButton1Click:Connect(safe(function()
  local abs=c.AbsolutePosition local m=UIS:GetMouseLocation()
  ripple(c,m.X-abs.X,m.Y-abs.Y)
  cb()
 end))
 return c
end

local function dd(p,title,sub,icon,key,opts,cb)
 local c=card(p,title,sub,icon)
 local val=create("TextLabel",{Size=UDim2.fromOffset(80,16),Position=UDim2.new(1,-94,0.5,-8),BackgroundTransparency=1,
  Text=tostring(F[key]),TextColor3=ACCENT,Font=Enum.Font.GothamBold,TextSize=10,TextXAlignment=Enum.TextXAlignment.Right},c)
 local list=create("Frame",{Size=UDim2.new(0,110,0,0),Position=UDim2.new(1,-110,1,4),BackgroundColor3=ELEM,
  BorderSizePixel=0,Visible=false,AutomaticSize=Enum.AutomaticSize.Y,ZIndex=20},c)
 corner(list,8) stroke(list,ACCENT,1.5,0)
 create("UIListLayout",{Padding=UDim.new(0,3)},list)
 for _,o in ipairs(opts) do
  local ob=create("TextButton",{Size=UDim2.new(1,-8,0,28),BackgroundColor3=CARD,Text=o,TextColor3=TEXT,
   Font=Enum.Font.GothamMedium,TextSize=10,BorderSizePixel=0,ZIndex=21},list)
  corner(ob,6)
  ob.MouseButton1Click:Connect(safe(function()
   F[key]=o val.Text=o list.Visible=false
   if cb then cb(o) end
   requestSave()
  end))
 end
 local btn=create("TextButton",{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,Text=""},c)
 btn.MouseButton1Click:Connect(function() list.Visible=not list.Visible end)
 return c
end

--==================== ESTADO =================================
local espData,hitboxData,lastSafe={},{},Vector3.zero
local COLORS={Roxo=Color3.fromRGB(168,110,255),Verde=Color3.fromRGB(110,240,150),Vermelho=Color3.fromRGB(255,90,90),
 Azul=Color3.fromRGB(90,160,255),Branco=Color3.new(1,1,1),Rosa=Color3.fromRGB(255,120,210),Ciano=Color3.fromRGB(110,230,255)}
local function espCol() return COLORS[F.espColor] or ACCENT end
local function hbCol() return COLORS[F.hitboxColor] or ACCENT end
local function crCol() return COLORS[F.crossColor] or ACCENT end

local function clearEsp(p)
 local d=espData[p]
 if d then for _,o in pairs(d) do pcall(function() o:Destroy() end) end espData[p]=nil end
end

local function buildEsp(p,char)
 local h=char:FindFirstChild("Head") if not h then return end
 local hl=Instance.new("Highlight")
 hl.Adornee=char hl.FillColor=espCol() hl.FillTransparency=F.chams/100
 hl.OutlineColor=espCol() hl.DepthMode=Enum.HighlightDepthMode.AlwaysOnTop hl.Parent=PARENT
 local bg=Instance.new("BillboardGui")
 bg.Adornee=h bg.Size=UDim2.fromOffset(190,44) bg.StudsOffset=Vector3.new(0,2.4,0)
 bg.AlwaysOnTop=true bg.MaxDistance=1200 bg.Parent=PARENT
 local txt=Instance.new("TextLabel")
 txt.Size=UDim2.new(1,0,0,18) txt.BackgroundTransparency=1 txt.TextColor3=Color3.new(1,1,1)
 txt.TextStrokeTransparency=0.3 txt.Font=Enum.Font.GothamBold txt.TextSize=F.espTextSize txt.Parent=bg
 local tl=Instance.new("TextLabel")
 tl.Size=UDim2.new(1,0,0,12) tl.Position=UDim2.new(0,0,0,18) tl.BackgroundTransparency=1
 tl.TextColor3=Color3.fromRGB(220,210,240) tl.TextStrokeTransparency=0.4
 tl.Font=Enum.Font.GothamMedium tl.TextSize=9 tl.Parent=bg
 local hb=Instance.new("Frame")
 hb.Size=UDim2.new(1,-40,0,4) hb.Position=UDim2.new(0,20,0,32) hb.BackgroundColor3=Color3.fromRGB(50,44,68)
 hb.BorderSizePixel=0 hb.Parent=bg
 local hf=Instance.new("Frame")
 hf.Size=UDim2.fromScale(1,1) hf.BackgroundColor3=Color3.fromRGB(110,240,150) hf.BorderSizePixel=0 hf.Parent=hb
 local glow=Instance.new("PointLight")
 glow.Brightness=1.6 glow.Range=9 glow.Color=espCol() glow.Enabled=F.espGlow glow.Parent=h
 espData[p]={hl=hl,bg=bg,txt=txt,tl=tl,hb=hb,hf=hf,glow=glow}
end

local function clearHitboxes() for _,h in pairs(hitboxData) do pcall(function() h:Destroy() end) end hitboxData={} end

local function applyHitbox()
 clearHitboxes()
 if not F.hitbox then return end
 local char=LP.Character if not char then return end
 local names={}
 if F.hitboxPart=="Head" or F.hitboxPart=="Both" then table.insert(names,"Head") end
 if F.hitboxPart=="Torso" or F.hitboxPart=="Both" then table.insert(names,"UpperTorso") table.insert(names,"Torso") end
 for _,n in ipairs(names) do
  local base=char:FindFirstChild(n)
  if base then
   local p=Instance.new("Part")
   p.Name="ZayvennHitbox" p.Size=Vector3.new(F.hitboxSize,F.hitboxSize,F.hitboxSize)
   p.Transparency=F.hitboxTransp p.Color=hbCol() p.Material=Enum.Material[F.hitboxMat] or Enum.Material.ForceField
   p.CanCollide=false p.Massless=true p.CFrame=base.CFrame
   local w=Instance.new("WeldConstraint") w.Part0=base w.Part1=p w.Parent=p
   p.Parent=char hitboxData[n]=p
  end
 end
end

local locked,lockTime=nil,0

local function partOf(p)
 if not p.Character then return nil end
 if F.aimPart=="Torso" then return p.Character:FindFirstChild("UpperTorso") or p.Character:FindFirstChild("Torso") or p.Character:FindFirstChild("Head") end
 return p.Character:FindFirstChild("Head")
end

local function validTarget(p)
 if not p or p==LP or not p.Character then return false end
 local hum=p.Character:FindFirstChildOfClass("Humanoid") local part=partOf(p)
 if not (hum and part and hum.Health>0) then return false end
 local sp,on=Cam:WorldToViewportPoint(part.Position)
 if not on then return false end
 return (Vector2.new(sp.X,sp.Y)-Cam.ViewportSize/2).Magnitude<=F.fov
end

local function scanTarget()
 local best,bd=nil,math.huge local c=Cam.ViewportSize/2
 for _,p in ipairs(Players:GetPlayers()) do
  if p~=LP and p.Character then
   local hum=p.Character:FindFirstChildOfClass("Humanoid") local part=partOf(p)
   if hum and part and (hum.Health>0 or not F.aimIgnoreDead) then
    local sp,on=Cam:WorldToViewportPoint(part.Position)
    if on then
     local d=(Vector2.new(sp.X,sp.Y)-c).Magnitude
     if d<=F.fov and d<bd then best,bd=p,d end
    end
   end
  end
 end
 return best
end

local function getTarget()
 if F.sticky and locked and validTarget(locked) and (os.clock()-lockTime)<3 then lockTime=os.clock() return locked end
 local t=scanTarget()
 if t then locked,lockTime=t,os.clock() end
 return t
end

local function aimAt(p,alpha)
 local part=p and partOf(p) if not part then return end
 local pos=part.Position
 if F.aimPredict and part.AssemblyLinearVelocity then pos+=part.AssemblyLinearVelocity*0.08 end
 local goal=CFrame.lookAt(Cam.CFrame.Position,pos)
 if F.lockMode=="Total" then Cam.CFrame=goal else Cam.CFrame=Cam.CFrame:Lerp(goal,alpha) end
end

local function tpPlayer(name)
 local p=Players:FindFirstChild(name)
 if p and p.Character and p.Character:FindFirstChild("HumanoidRootPart") and LP.Character then
  LP.Character.HumanoidRootPart.CFrame=p.Character.HumanoidRootPart.CFrame*CFrame.new(0,0,3)
 end
end
local function fireTouch(a,b) if HAS_TOUCH then pcall(function() firetouchinterest(a,b,0) firetouchinterest(a,b,1) end) end end

--==================== ABAS ===================================
makeTab("Principal",">",1) makeTab("Combate","!",2) makeTab("Movimento","~",3) makeTab("Visual","*",4)
makeTab("Sistema","#",5) makeTab("Jogadores","@",6) makeTab("Mundo","+",7) makeTab("Config","=",8)
local P0,PC,PM,PV,PS,PJ,PW,PF
for n,p in pairs(pages) do
 if n=="Principal" then P0=p elseif n=="Combate" then PC=p elseif n=="Movimento" then PM=p elseif n=="Visual" then PV=p
 elseif n=="Sistema" then PS=p elseif n=="Jogadores" then PJ=p elseif n=="Mundo" then PW=p elseif n=="Config" then PF=p end
end

--==================== PRINCIPAL ==============================
section(P0,"essencial")
tg(P0,"Aim assist","Segure AIM","!","aim",function(v) fovCircle.Visible=v end)
tg(P0,"ESP geral","Contorno + nome + vida","E","esp",nil)
tg(P0,"Fly","D-pad na tela","~","fly",nil)
tg(P0,"Speed","Velocidade custom","S","speed",nil)
tg(P0,"Hitbox","Área de acerto maior","H","hitbox",applyHitbox)
tg(P0,"BOOST FPS","Anti-lag agressivo","#","antilag",function(v) setBoost(v) end)
ac(P0,"Resetar tudo","Desliga todos os hacks","R",function() resetAll() end)
section(P0,"presets")
ac(P0,"PvP","Aim + ESP + hitbox","P",function() F.aim=true F.esp=true F.hitbox=true applyHitbox() toast("preset PvP") end)
ac(P0,"Farm","Speed + coletar","F",function() F.speed=true F.collect=true F.autojump=true toast("preset Farm") end)
ac(P0,"Explorar","Fly + noclip","X",function() F.fly=true F.noclip=true F.fullbright=true toast("preset Explorar") end)
ac(P0,"Furtivo","Só velocidade","G",function() F.esp=false F.box=false F.names=false F.speed=true F.noclip=true toast("preset Furtivo") end)

--==================== COMBATE ================================
section(PC,"mira")
tg(PC,"Aim assist","Segure AIM, RMB ou E","!","aim",function(v) fovCircle.Visible=v end)
dd(PC,"Modo de mira","Total gruda no alvo","M","lockMode",{"Total","Suave"},nil)
sl(PC,"FOV","Raio de busca","O","fov",40,400,function(v) fovCircle.Size=UDim2.fromOffset(v*2,v*2) end)
sl(PC,"Suavização","Só no modo suave","S","smooth",5,100,nil)
dd(PC,"Parte alvo","Onde mirar","T","aimPart",{"Head","Torso"},nil)
dd(PC,"Cor do FOV","Anel de mira","C","fovColor",{"Roxo","Verde","Vermelho","Azul","Branco","Rosa","Ciano"},nil)
sl(PC,"Espessura FOV","Anel mais grosso","W","fovThick",1,6,nil)
tg(PC,"Alvo grudado","Mantém o mesmo alvo","G","sticky",nil)
tg(PC,"Auto atirar","Dispara ao travar","F","autoFire",nil)
tg(PC,"Predição","Compensa movimento","P","aimPredict",nil)
tg(PC,"Ignorar mortos","Pula quem caiu","D","aimIgnoreDead",nil)
ac(PC,"Snap aim","Trava na hora","Z",function() local t=getTarget() if t then aimAt(t,1) end end)
ac(PC,"Soltar alvo","Limpa o alvo","L",function() locked=nil toast("alvo solto") end)
ac(PC,"TP atrás do alvo","Cola nas costas","B",function()
 local p=locked
 if p and p.Character and p.Character:FindFirstChild("HumanoidRootPart") and LP.Character then
  LP.Character.HumanoidRootPart.CFrame=p.Character.HumanoidRootPart.CFrame*CFrame.new(0,0,-3.5) toast("tp atrás")
 else toast("nenhum alvo") end
end)
ac(PC,"TP acima do alvo","Cai em cima","U",function()
 local p=locked
 if p and p.Character and p.Character:FindFirstChild("HumanoidRootPart") and LP.Character then
  LP.Character.HumanoidRootPart.CFrame=p.Character.HumanoidRootPart.CFrame*CFrame.new(0,8,0)
 else toast("nenhum alvo") end
end)
section(PC,"hitbox")
tg(PC,"Hitbox expandida","Amplia a área","H","hitbox",applyHitbox)
sl(PC,"Tamanho","Tamanho da hitbox","H","hitboxSize",2,40,applyHitbox)
sl(PC,"Transparência","Visibilidade","V","hitboxTransp",0,100,applyHitbox)
dd(PC,"Cor da hitbox","Paleta","C","hitboxColor",{"Roxo","Verde","Vermelho","Azul","Branco","Rosa","Ciano"},applyHitbox)
dd(PC,"Material","Aparência","M","hitboxMat",{"ForceField","Neon","Glass","SmoothPlastic"},applyHitbox)
dd(PC,"Aplicar em","Cabeça, torso ou ambos","P","hitboxPart",{"Head","Torso","Both"},applyHitbox)
section(PC,"automático")
tg(PC,"Kill aura","Dano por toque","K","killAura",nil)
sl(PC,"Alcance","Raio da aura","R","auraRange",4,40,nil)
sl(PC,"Intervalo","Menor = mais rápido","I","auraDelay",0.05,1,nil)
tg(PC,"Auto clicker","Cliques automáticos","C","clicker",nil)
sl(PC,"CPS","Cliques por segundo","C","clickerCps",1,25,nil)
tg(PC,"Hitmarker","Marca ao atirar","X","hitmarker",nil)

--==================== MOVIMENTO ==============================
section(PM,"velocidade")
tg(PM,"Speed hack","Velocidade customizada","S","speed",nil)
sl(PM,"WalkSpeed","Valor","S","speedVal",8,400,nil)
ac(PM,"Speed 16","Normal","1",function() F.speedVal=16 F.speed=true end)
ac(PM,"Speed 32","Rápido","2",function() F.speedVal=32 F.speed=true end)
ac(PM,"Speed 64","Muito rápido","3",function() F.speedVal=64 F.speed=true end)
ac(PM,"Speed 120","Extremo","4",function() F.speedVal=120 F.speed=true end)
tg(PM,"Sprint auto","Dobra a velocidade","R","sprintAuto",nil)
tg(PM,"Jump power","Força do pulo","J","jump",nil)
sl(PM,"JumpPower","Valor do pulo","J","jumpVal",50,600,nil)
ac(PM,"Jump 50","Padrão","5",function() F.jumpVal=50 F.jump=true end)
ac(PM,"Jump 200","Alto","6",function() F.jumpVal=200 F.jump=true end)
tg(PM,"Pulo infinito","Pula sem tocar o chão","I","infJump",nil)
tg(PM,"Auto jump","Pula sozinho","A","autojump",nil)
tg(PM,"Bunny hop","Pula ao pousar","Y","bunnyhop",nil)
section(PM,"voo")
tg(PM,"Fly","Use o d-pad","F","fly",nil)
sl(PM,"Velocidade do voo","Ajuste","V","flySpeed",20,300,nil)
ac(PM,"Fly 30","Lento","7",function() F.flySpeed=30 end)
ac(PM,"Fly 70","Médio","8",function() F.flySpeed=70 end)
ac(PM,"Fly 150","Rápido","9",function() F.flySpeed=150 end)
tg(PM,"Noclip","Atravessa paredes","N","noclip",nil)
ac(PM,"Dash frente","Impulso","D",function()
 local h=LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")
 if h then h.AssemblyLinearVelocity=Cam.CFrame.LookVector*140 end
end)
ac(PM,"Dash esquerda","Impulso lateral","<",function()
 local h=LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")
 if h then h.AssemblyLinearVelocity=-Cam.CFrame.RightVector*140 end
end)
ac(PM,"Dash direita","Impulso lateral",">",function()
 local h=LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")
 if h then h.AssemblyLinearVelocity=Cam.CFrame.RightVector*140 end
end)
section(PM,"teleporte")
tg(PM,"Auto TP","Segue o alvo escolhido","T","autoTp",nil)
ac(PM,"TP para o centro","Onde a câmera aponta","M",function()
 local m=UIS:GetMouseLocation() local r=Cam:ViewportPointToRay(m.X,m.Y)
 local hit=workspace:Raycast(r.Origin,r.Direction*5000)
 if hit and LP.Character then LP.Character.HumanoidRootPart.CFrame=CFrame.new(hit.Position+Vector3.new(0,3,0)) end
end)
ac(PM,"TP para o spawn","Volta ao nascimento","S",function()
 local sp=workspace:FindFirstChildOfClass("SpawnLocation")
 if sp and LP.Character then LP.Character.HumanoidRootPart.CFrame=sp.CFrame+Vector3.new(0,4,0) else toast("sem spawn") end
end)
ac(PM,"Subir 50","TP vertical","^",function() if LP.Character then LP.Character.HumanoidRootPart.CFrame*=CFrame.new(0,50,0) end end)
ac(PM,"Descer 50","TP vertical","v",function() if LP.Character then LP.Character.HumanoidRootPart.CFrame*=CFrame.new(0,-50,0) end end)
ac(PM,"Subir 200","TP vertical alto","U",function() if LP.Character then LP.Character.HumanoidRootPart.CFrame*=CFrame.new(0,200,0) end end)
tg(PM,"Anti-void","Volta ao chão ao cair","V","antiVoid",nil)
tg(PM,"Anti-fling","Evita ser arremessado","X","antiFling",nil)
tg(PM,"Travar câmera","Câmera fixa no alvo","C","lockCam",nil)
tg(PM,"Olhar no alvo","Câmera mira sozinha","O","lookTarget",nil)
sl(PM,"Escala do corpo","Tamanho (%)","E","charScale",40,200,function(v)
 local hum=LP.Character and LP.Character:FindFirstChildOfClass("Humanoid")
 if hum then local s=v/100 hum.BodyHeightScale=s hum.BodyWidthScale=s hum.BodyDepthScale=s hum.HeadScale=s end
end)
ac(PM,"Escala normal","100%","0",function() F.charScale=100
 local hum=LP.Character and LP.Character:FindFirstChildOfClass("Humanoid")
 if hum then hum.BodyHeightScale=1 hum.BodyWidthScale=1 hum.BodyDepthScale=1 hum.HeadScale=1 end
end)
ac(PM,"Agachar","70% de altura","Q",function()
 local hum=LP.Character and LP.Character:FindFirstChildOfClass("Humanoid")
 if hum then hum.BodyHeightScale=0.7 end
end)

--==================== VISUAL =================================
section(PV,"esp")
tg(PV,"ESP jogadores","Liga o destaque","E","esp",nil)
tg(PV,"Contorno","Caixa ao redor","B","box",nil)
tg(PV,"Nome + distância","Texto acima","N","names",nil)
tg(PV,"Barra de vida","Vida do alvo","H","hpbar",nil)
tg(PV,"Vida em número","Mostra HP exato","V","hpnum",nil)
tg(PV,"Mostrar ferramenta","Arma equipada","F","espTool",nil)
tg(PV,"Alvo em cor destaque","Cor diferente no travado","A","espTarget",nil)
tg(PV,"Glow no alvo","Luz no personagem","G","espGlow",nil)
tg(PV,"Destacar eu mesmo","Inclui você","I","espLocal",nil)
if HAS_DRAW then tg(PV,"Tracers","Linhas até o alvo","L","tracers",nil) end
dd(PV,"Cor do ESP","Paleta","C","espColor",{"Roxo","Verde","Vermelho","Azul","Branco","Rosa","Ciano"},nil)
sl(PV,"Tamanho do texto","Fonte do nome","T","espTextSize",8,22,nil)
sl(PV,"Transparência chams","Preenchimento","X","chams",0,100,nil)
section(PV,"ambiente")
tg(PV,"Fullbright","Ilumina o mapa","F","fullbright",nil)
tg(PV,"Remover fog","Tira a neblina","G","nofog",nil)
tg(PV,"Remover blur","Desliga efeitos","U","noblur",nil)
tg(PV,"Sombras","Sombras do mapa","S","shadows",nil)
tg(PV,"Bloom","Brilho","B","bloom",nil)
tg(PV,"X-ray mapa","Mapa translúcido","Y","xray",nil)
tg(PV,"Remover céu","Sem skybox","K","noSky",nil)
tg(PV,"Sem animações","Congela animação","Z","noAnim",nil)
sl(PV,"Hora do dia","Sol e lua","H","timeVal",0,24,nil)
sl(PV,"FOV da câmera","Campo de visão","V","camFov",40,120,nil)
sl(PV,"Exposição","Brilho da imagem","E","exposure",-3,3,nil)
sl(PV,"Saturação","Cor da imagem","S","saturation",-1,1,nil)
sl(PV,"Contraste","Contraste","C","contrast",-1,1,nil)
sl(PV,"Distância do fog","Alcance da neblina","D","fogFar",100,5000,nil)
tg(PV,"Esconder acessórios","Some com chapéus","A","hideAcc",nil)
tg(PV,"Esconder acessórios alheios","Chapéus dos outros","O","hideOthersAcc",nil)
tg(PV,"Esconder meu corpo","Só a câmera","Q","hideBody",nil)
tg(PV,"Esconder jogadores distantes","Some os longe","R","hideFar",nil)
sl(PV,"Distância limite","Raio do esconder","P","hideFarDist",50,800,nil)
tg(PV,"Remover sons","Silencia o jogo","M","nosound",function(v) SS.Volume=v and 0 or 1 end)
tg(PV,"Trail no personagem","Rastro roxo","L","trail",nil)
section(PV,"hud")
tg(PV,"Mira central","Crosshair","X","crosshair",nil)
dd(PV,"Estilo da mira","Formato","S","crossStyle",{"Cruz","Ponto","Círculo"},nil)
dd(PV,"Cor da mira","Paleta","C","crossColor",{"Roxo","Verde","Vermelho","Azul","Branco","Rosa","Ciano"},nil)
sl(PV,"Tamanho da mira","Tamanho","T","crossSize",6,40,nil)
sl(PV,"Espessura da mira","Grossura","W","crossThick",1,6,nil)
tg(PV,"Mira arco-íris","Cores girando","G","rainbow",nil)
tg(PV,"Vinheta roxa","Borda escurecida","V","vignette",nil)
tg(PV,"Scanlines","Linhas de TV","L","scanlines",nil)
tg(PV,"HUD do alvo","Nome e vida do alvo","H","targetHud",nil)
tg(PV,"Seta do alvo","Aponta alvo fora da tela","A","arrowTarget",nil)
tg(PV,"Coordenadas","Posição atual","P","coords",nil)
tg(PV,"FPS / ping","Monitor","F","stats",nil)
tg(PV,"Gráfico de FPS","Histórico","G","fpsgraph",nil)
tg(PV,"Contador de jogadores","Jogadores no servidor","J","playercount",nil)
tg(PV,"Memória","Uso de memória","M","memShow",nil)
tg(PV,"Partes no mapa","Contagem de partes","B","partsShow",nil)
tg(PV,"Watermark","Marca d'água","W","watermark",nil)

--==================== SISTEMA ================================
section(PS,"desempenho")
tg(PS,"BOOST FPS","Preset agressivo","#","antilag",function(v) setBoost(v) end)
ac(PS,"Boost leve","Só sombras off","1",function() Lighting.GlobalShadows=false setQuality(12) toast("boost leve") end)
ac(PS,"Boost médio","Sombras + partículas","2",function() Lighting.GlobalShadows=false setQuality(5)
 for _,d in ipairs(workspace:GetDescendants()) do if d:IsA("ParticleEmitter") then d.Enabled=false end end toast("boost médio") end)
sl(PS,"Qualidade gráfica","Nível de renderização","Q","quality",1,21,function(v) setQuality(v) end)
sl(PS,"Limite de FPS","Teto de quadros","F","fpsCap",30,240,function(v) if HAS_FPS then pcall(setfpscap,v) end end)
ac(PS,"FPS 30","Trava em 30","3",function() if HAS_FPS then pcall(setfpscap,30) end end)
ac(PS,"FPS 60","Trava em 60","6",function() if HAS_FPS then pcall(setfpscap,60) end end)
ac(PS,"FPS 240","Desbloqueia","9",function() if HAS_FPS then pcall(setfpscap,240) end end)
tg(PS,"Anti-lag automático","Limpa lixo em loop","A","economy",nil)
ac(PS,"Remover partículas","Limpa emissores","P",function()
 for _,d in ipairs(workspace:GetDescendants()) do if d:IsA("ParticleEmitter") then d.Enabled=false end end toast("partículas off")
end)
ac(PS,"Remover beams","Remove feixes","B",function()
 for _,d in ipairs(workspace:GetDescendants()) do if d:IsA("Beam") then d.Enabled=false end end toast("beams off")
end)
ac(PS,"Remover trails","Remove rastros","T",function()
 for _,d in ipairs(workspace:GetDescendants()) do if d:IsA("Trail") then d.Enabled=false end end toast("trails off")
end)
ac(PS,"Remover luzes","Remove PointLight","L",function()
 for _,d in ipairs(workspace:GetDescendants()) do if d:IsA("PointLight") then d.Enabled=false end end toast("luzes off")
end)
ac(PS,"Remover texturas","Some com decalques","X",function()
 for _,d in ipairs(workspace:GetDescendants()) do if d:IsA("Decal") or d:IsA("Texture") then d.Transparency=1 end end toast("texturas off")
end)
ac(PS,"Remover efeitos","Desliga post effects","E",function()
 for _,e in ipairs(Lighting:GetChildren()) do if e:IsA("PostEffect") then e.Enabled=false end end toast("efeitos off")
end)
ac(PS,"Limpar lixo","Remove partes soltas","C",function()
 for _,v in ipairs(workspace:GetChildren()) do if v:IsA("Part") and v.Name:find("Zayvenn") then v:Destroy() end end toast("limpo")
end)
ac(PS,"Restaurar gráficos","Volta ao normal","R",function()
 Lighting.GlobalShadows=oldShadow Lighting.FogEnd=oldFog setQuality(21) toast("restaurado")
end)
section(PS,"câmera")
tg(PS,"Primeira pessoa","Trava em 1ª pessoa","1","firstPerson",nil)
ac(PS,"Zoom máximo","Afasta a câmera","Z",function() LP.CameraMaxZoomDistance=400 toast("zoom 400") end)
ac(PS,"Resetar zoom","Volta ao padrão","R",function() LP.CameraMaxZoomDistance=128 end)
tg(PS,"Freecam","Câmera livre","F","freecam",nil)
tg(PS,"Freeze eu","Trava o corpo","Z","freezeMe",nil)
tg(PS,"Auto respawn","Renasce sozinho","A","autoRespawn",nil)

--==================== JOGADORES ==============================
section(PJ,"lista")
local pList=create("ScrollingFrame",{Size=UDim2.new(1,0,0,240),BackgroundColor3=CARD,BorderSizePixel=0,ScrollBarThickness=4,
 CanvasSize=UDim2.new(0,0,0,0),AutomaticCanvasSize=Enum.AutomaticSize.Y,ScrollBarImageColor3=ACCENT,LayoutOrder=nO()},PJ)
corner(pList,8) stroke(pList,LINE,1,0.5)
create("UIListLayout",{Padding=UDim.new(0,3)},pList)
create("UIPadding",{PaddingTop=UDim.new(0,5),PaddingLeft=UDim.new(0,5),PaddingRight=UDim.new(0,5)},pList)

local function refreshList()
 for _,c in ipairs(pList:GetChildren()) do if c:IsA("Frame") then c:Destroy() end end
 for _,p in ipairs(Players:GetPlayers()) do
  if p~=LP then
   local row=create("Frame",{Size=UDim2.new(1,-6,0,32),BackgroundColor3=ELEM,BorderSizePixel=0},pList)
   corner(row,6)
   create("TextLabel",{Size=UDim2.new(1,-70,1,0),Position=UDim2.new(0,8,0,0),BackgroundTransparency=1,Text=p.DisplayName,
    TextXAlignment=Enum.TextXAlignment.Left,TextColor3=TEXT,Font=Enum.Font.GothamMedium,TextSize=10,TextTruncate=Enum.TextTruncate.AtEnd},row)
   local tb=create("TextButton",{Size=UDim2.new(0,46,0,22),Position=UDim2.new(1,-54,0.5,0),AnchorPoint=Vector2.new(0,0.5),
    BackgroundColor3=ACCENT2,Text="TP",TextColor3=TEXT,Font=Enum.Font.GothamBold,TextSize=9,BorderSizePixel=0},row)
   corner(tb,6)
   tb.MouseButton1Click:Connect(safe(function() F.tpTarget=p.Name tpPlayer(p.Name) toast("tp "..p.DisplayName) end))
   local fb=create("TextButton",{Size=UDim2.new(0,24,0,22),Position=UDim2.new(1,-82,0.5,0),AnchorPoint=Vector2.new(0,0.5),
    BackgroundColor3=Color3.fromRGB(62,52,86),Text="F",TextColor3=TEXT,Font=Enum.Font.GothamBold,TextSize=9,BorderSizePixel=0},row)
   corner(fb,6)
   fb.MouseButton1Click:Connect(safe(function() F.frozen=p.Name toast("freeze "..p.DisplayName) end))
   local sb=create("TextButton",{Size=UDim2.new(0,24,0,22),Position=UDim2.new(1,-110,0.5,0),AnchorPoint=Vector2.new(0,0.5),
    BackgroundColor3=Color3.fromRGB(62,52,86),Text="S",TextColor3=TEXT,Font=Enum.Font.GothamBold,TextSize=9,BorderSizePixel=0},row)
   corner(sb,6)
   sb.MouseButton1Click:Connect(safe(function()
    locked=p lockTime=os.clock()
    local hum=p.Character and p.Character:FindFirstChildOfClass("Humanoid")
    if hum then Cam.CameraSubject=hum toast("espectando "..p.DisplayName) end
   end))
  end
 end
end
section(PJ,"ações")
ac(PJ,"Atualizar lista","Recarrega os jogadores","R",refreshList)
ac(PJ,"TP mais próximo","Jogador perto","N",function()
 local best,bd=nil,math.huge
 for _,p in ipairs(Players:GetPlayers()) do
  if p~=LP and p.Character and p.Character:FindFirstChild("HumanoidRootPart") and LP.Character then
   local d=(LP.Character.HumanoidRootPart.Position-p.Character.HumanoidRootPart.Position).Magnitude
   if d<bd then best,bd=p,d end
  end
 end
 if best then tpPlayer(best.Name) end
end)
ac(PJ,"TP mais longe","Jogador distante","D",function()
 local best,bd=nil,-1
 for _,p in ipairs(Players:GetPlayers()) do
  if p~=LP and p.Character and p.Character:FindFirstChild("HumanoidRootPart") and LP.Character then
   local d=(LP.Character.HumanoidRootPart.Position-p.Character.HumanoidRootPart.Position).Magnitude
   if d>bd then best,bd=p,d end
  end
 end
 if best then tpPlayer(best.Name) end
end)
ac(PJ,"TP aleatório","Jogador sorteado","A",function()
 local list={}
 for _,p in ipairs(Players:GetPlayers()) do if p~=LP and p.Character then table.insert(list,p) end end
 if #list>0 then local p=list[math.random(1,#list)] F.tpTarget=p.Name tpPlayer(p.Name) end
end)
ac(PJ,"Copiar nome do alvo","Copia o alvo travado","C",function()
 if locked and HAS_CLIP then pcall(setclipboard,locked.Name) toast("copiado") end
end)
ac(PJ,"Copiar lista de jogadores","Copia todos os nomes","L",function()
 local names={}
 for _,p in ipairs(Players:GetPlayers()) do table.insert(names,p.Name) end
 if HAS_CLIP then pcall(setclipboard,table.concat(names,", ")) toast("copiado") end
end)
ac(PJ,"Descongelar todos","Solta todos","F",function()
 for _,p in ipairs(Players:GetPlayers()) do
  if p~=LP and p.Character then local h=p.Character:FindFirstChild("HumanoidRootPart") if h then h.Anchored=false end end
 end
 F.frozen=nil
end)

--==================== MUNDO ==================================
section(PW,"física")
sl(PW,"Gravidade","Força da gravidade","G","grav",0,400,nil)
ac(PW,"Gravidade 0","Flutua","0",function() F.grav=0 end)
ac(PW,"Gravidade 196","Normal","1",function() F.grav=196 end)
tg(PW,"Plataforma nos pés","Base flutuante","P","platform",nil)
section(PW,"waypoints")
ac(PW,"Salvar ponto 1","Guarda local","1",function() w1=LP.Character and LP.Character.HumanoidRootPart.CFrame toast("salvo 1") end)
ac(PW,"Ir para ponto 1","Volta ao ponto","1",function() if w1 and LP.Character then LP.Character.HumanoidRootPart.CFrame=w1 end end)
ac(PW,"Salvar ponto 2","Guarda local","2",function() w2=LP.Character and LP.Character.HumanoidRootPart.CFrame toast("salvo 2") end)
ac(PW,"Ir para ponto 2","Volta ao ponto","2",function() if w2 and LP.Character then LP.Character.HumanoidRootPart.CFrame=w2 end end)
ac(PW,"Salvar ponto 3","Guarda local","3",function() w3=LP.Character and LP.Character.HumanoidRootPart.CFrame toast("salvo 3") end)
ac(PW,"Ir para ponto 3","Volta ao ponto","3",function() if w3 and LP.Character then LP.Character.HumanoidRootPart.CFrame=w3 end end)
ac(PW,"Salvar ponto 4","Guarda local","4",function() w4=LP.Character and LP.Character.HumanoidRootPart.CFrame toast("salvo 4") end)
ac(PW,"Ir para ponto 4","Volta ao ponto","4",function() if w4 and LP.Character then LP.Character.HumanoidRootPart.CFrame=w4 end end)
ac(PW,"Salvar ponto 5","Guarda local","5",function() w5=LP.Character and LP.Character.HumanoidRootPart.CFrame toast("salvo 5") end)
ac(PW,"Ir para ponto 5","Volta ao ponto","5",function() if w5 and LP.Character then LP.Character.HumanoidRootPart.CFrame=w5 end end)
ac(PW,"Copiar posição","Copia X,Y,Z","C",function()
 if HAS_CLIP and LP.Character then local p=LP.Character.HumanoidRootPart.Position setclipboard(p.X..","..p.Y..","..p.Z) toast("copiado") end
end)
section(PW,"itens")
ac(PW,"Coletar itens próximos","Toca em itens ao redor","I",function()
 local hrp=LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") if not hrp then return end
 local n=0
 for _,d in ipairs(workspace:GetDescendants()) do
  if d:IsA("BasePart") and d~=hrp and (d.Name:lower():find("coin") or d.Name:lower():find("tool") or d.Name:lower():find("chest") or d.Name:lower():find("item")) then
   if (d.Position-hrp.Position).Magnitude<40 then fireTouch(hrp,d) n+=1 end
  end
 end
 toast("itens: "..n)
end)
tg(PW,"Auto coletar","Coleta em loop","A","collect",nil)
ac(PW,"Contar ferramentas no mapa","Quantas tools existem","T",function()
 local n=0
 for _,d in ipairs(workspace:GetDescendants()) do if d:IsA("Tool") then n+=1 end end
 toast("tools: "..n)
end)
section(PW,"personagem")
ac(PW,"Resetar","Mata o personagem","R",function() if LP.Character then LP.Character:BreakJoints() end end)
ac(PW,"Reaplicar hitbox","Recria a hitbox","H",applyHitbox)
ac(PW,"Equipar 1ª ferramenta","Pega a arma da mochila","E",function()
 local bp=LP:FindFirstChild("Backpack") local t=bp and bp:FindFirstChildOfClass("Tool")
 if t and LP.Character then t.Parent=LP.Character end
end)
section(PW,"servidor")
ac(PW,"Rejoin","Entra de novo","J",function() TS:Teleport(game.PlaceId,LP) end)
ac(PW,"Server hop","Servidor aleatório","H",function()
 local ok,r=pcall(function() return game:HttpGet("https://games.roblox.com/v1/games/"..game.PlaceId.."/servers/Public?sortOrder=Asc&limit=100") end)
 if not ok then return toast("falhou") end
 local d=HttpS:JSONDecode(r)
 for _,s in ipairs(d.data or {}) do
  if s.playing<s.maxPlayers and s.id~=game.JobId then pcall(function() TS:TeleportToPlaceInstance(game.PlaceId,s.id,LP) end) return end
 end
 toast("nenhum servidor")
end)
ac(PW,"Copiar JobId","ID do servidor","I",function() if HAS_CLIP then pcall(setclipboard,game.JobId) toast("copiado") end end)
ac(PW,"Info do servidor","Jogadores / máximo","S",function() toast(#Players:GetPlayers().." de "..Players.MaxPlayers.." slots") end)

--==================== CONFIG =================================
section(PF,"dados")
tg(PF,"Auto save","Salva as opções","S","autoSave",nil)
ac(PF,"Salvar agora","Grava a config","G",function() saveCfg() toast("salvo") end)
ac(PF,"Apagar config","Remove o arquivo","A",function()
 if HAS_FILE and isfile and isfile(FILE) then pcall(function() delfile(FILE) end) toast("apagado") end
end)
section(PF,"comportamento")
tg(PF,"Anti-AFK","Não cai por inatividade","K","antiAfk",nil)
tg(PF,"Auto rejoin","Reentra se cair","R","autoRejoin",nil)
tg(PF,"Auto execute","Reaplica após respawn","E","autoExec",nil)
tg(PF,"Modo silencioso","Sem avisos na tela","M","silent",nil)
tg(PF,"Alerta de entrada","Avisa quando alguém entra","A","alertJoin",nil)
section(PF,"sessão")
ac(PF,"Contar mortes vistas","Mortes desde que abriu","D",function() toast("mortes: "..deaths) end)
ac(PF,"Ver log","Últimos eventos","L",function() toast(logLines[#logLines] or "vazio") end)
ac(PF,"Diagnóstico","Testa recursos do executor","?",function()
 toast("file:"..(HAS_FILE and "ok" or "x").." clip:"..(HAS_CLIP and "ok" or "x").." draw:"..(HAS_DRAW and "ok" or "x"))
end)
ac(PF,"Destruir hub","Remove tudo","X",function() gui:Destroy() clearHitboxes() end)

function setQuality(v)
 if not HAS_SET then return end
 pcall(function()
  local items=Enum.QualityLevel:GetEnumItems()
  settings().Rendering.QualityLevel=items[math.clamp(v,1,#items)]
 end)
end

local boosted=false
function setBoost(on)
 if on==boosted then return end
 boosted=on
 if on then
  Lighting.GlobalShadows=false Lighting.FogEnd=260 setQuality(1)
  for _,e in ipairs(Lighting:GetChildren()) do if e:IsA("PostEffect") then e.Enabled=false end end
  for _,d in ipairs(workspace:GetDescendants()) do
   if d:IsA("ParticleEmitter") or d:IsA("Trail") or d:IsA("Beam") then d.Enabled=false end
  end
  toast("BOOST FPS ON")
 else
  Lighting.GlobalShadows=oldShadow Lighting.FogEnd=oldFog setQuality(21) toast("boost off")
 end
end

function resetAll()
 for _,k in ipairs({"esp","aim","hitbox","speed","jump","fly","noclip","infJump","autojump","autoTp",
  "antiVoid","fullbright","nofog","noblur","xray","trail","killAura","clicker","freezeMe","platform",
  "collect","firstPerson","freecam","autoRespawn","rainbow","scanlines"}) do F[k]=false end
 clearHitboxes() setBoost(false) toast("tudo desligado")
end

--==================== HUD ====================================
local hud=create("Frame",{Size=UDim2.fromScale(1,1),BackgroundTransparency=1,IgnoreGuiInset=true,ZIndex=1},gui)
local vign=create("Frame",{Size=UDim2.fromScale(1,1),BackgroundTransparency=1,Visible=F.vignette},hud)
local vignG=create("UIGradient",{Rotation=90,Transparency=NumberSequence.new({
 {Time=0,Value=0.35},{Time=0.35,Value=1},{Time=0.65,Value=1},{Time=1,Value=0.35}})},vign)
vign.BackgroundColor3=ACCENT2
local scan=create("Frame",{Size=UDim2.fromScale(1,1),BackgroundTransparency=1,Visible=F.scanlines},hud)
local scanG=create("UIGradient",{Rotation=90,Transparency=NumberSequence.new({
 {Time=0,Value=0.9},{Time=0.5,Value=1},{Time=1,Value=0.9}})},scan)
scan.BackgroundColor3=Color3.new(0,0,0)

local fovCircle=create("Frame",{Size=UDim2.fromOffset(F.fov*2,F.fov*2),Position=UDim2.new(0.5,0,0.5,0),
 AnchorPoint=Vector2.new(0.5,0.5),BackgroundTransparency=1,Visible=F.aim},hud)
corner(fovCircle,999) local fovStroke=stroke(fovCircle,ACCENT,1.5,0.3)

local cross=create("Frame",{Size=UDim2.fromOffset(14,14),Position=UDim2.new(0.5,0,0.5,0),AnchorPoint=Vector2.new(0.5,0.5),
 BackgroundTransparency=1,Visible=F.crosshair},hud)
local cH=create("Frame",{Size=UDim2.new(1,0,0,1.5),Position=UDim2.new(0,0,0.5,0),AnchorPoint=Vector2.new(0,0.5),
 BackgroundColor3=ACCENT,BorderSizePixel=0,BackgroundTransparency=0.1,Parent=cross})
local cV=create("Frame",{Size=UDim2.new(0,1.5,1,0),Position=UDim2.new(0.5,0,0,0),AnchorPoint=Vector2.new(0.5,0),
 BackgroundColor3=ACCENT,BorderSizePixel=0,BackgroundTransparency=0.1,Parent=cross})
local cDot=create("Frame",{Size=UDim2.fromOffset(3,3),Position=UDim2.new(0.5,0,0.5,0),AnchorPoint=Vector2.new(0.5,0.5),
 BackgroundColor3=ACCENT,BorderSizePixel=0,Parent=cross,Visible=false})
local cRing=create("Frame",{Size=UDim2.fromOffset(22,22),Position=UDim2.new(0.5,0,0.5,0),AnchorPoint=Vector2.new(0.5,0.5),
 BackgroundTransparency=1,Parent=cross,Visible=false})
corner(cRing,999) local cRingS=stroke(cRing,ACCENT,1.5,0.2)

local hitmark=create("TextLabel",{Size=UDim2.fromOffset(20,20),Position=UDim2.new(0.5,0,0.5,0),AnchorPoint=Vector2.new(0.5,0.5),
 BackgroundTransparency=1,Text="x",TextColor3=ACCENT,Font=Enum.Font.GothamBlack,TextSize=18,TextTransparency=1,ZIndex=6},hud)

local thud=create("Frame",{Size=UDim2.fromOffset(160,40),Position=UDim2.new(0.5,-80,1,-140),BackgroundColor3=CARD,
 BackgroundTransparency=0.25,BorderSizePixel=0,Visible=F.targetHud},hud)
corner(thud,8) stroke(thud,ACCENT,1.5,0.2)
local thudName=create("TextLabel",{Size=UDim2.new(1,-10,0,16),Position=UDim2.new(0,6,0,4),BackgroundTransparency=1,
 Text="—",TextXAlignment=Enum.TextXAlignment.Left,TextColor3=TEXT,Font=Enum.Font.GothamBold,TextSize=11},thud)
local thudBar=create("Frame",{Size=UDim2.new(1,-12,0,6),Position=UDim2.new(0,6,0,26),BackgroundColor3=Color3.fromRGB(50,44,68),BorderSizePixel=0},thud)
corner(thudBar,3)
local thudFill=create("Frame",{Size=UDim2.fromScale(1,1),BackgroundColor3=Color3.fromRGB(110,240,150),BorderSizePixel=0},thudBar)
corner(thudFill,3)

local arrow=create("TextLabel",{Size=UDim2.fromOffset(24,24),Position=UDim2.new(0.5,0,0.5,0),AnchorPoint=Vector2.new(0.5,0.5),
 BackgroundTransparency=1,Text="^",TextColor3=ACCENT,Font=Enum.Font.GothamBlack,TextSize=20,Visible=F.arrowTarget},hud)

local wm=create("TextLabel",{Size=UDim2.fromOffset(200,18),Position=UDim2.new(0,64,0,20),BackgroundTransparency=1,
 Text="ZAYVENN V10",TextXAlignment=Enum.TextXAlignment.Left,TextColor3=ACCENT,Font=Enum.Font.GothamBlack,TextSize=12,Visible=F.watermark},hud)
local statsLbl=create("TextLabel",{Size=UDim2.fromOffset(220,14),Position=UDim2.new(0,64,0,38),BackgroundTransparency=1,
 Text="",TextXAlignment=Enum.TextXAlignment.Left,TextColor3=MUTED,Font=Enum.Font.Code,TextSize=10,Visible=F.stats},hud)
local coordLbl=create("TextLabel",{Size=UDim2.fromOffset(220,14),Position=UDim2.new(0,64,0,54),BackgroundTransparency=1,
 Text="",TextXAlignment=Enum.TextXAlignment.Left,TextColor3=MUTED,Font=Enum.Font.Code,TextSize=10,Visible=F.coords},hud)
local pcLbl=create("TextLabel",{Size=UDim2.fromOffset(220,14),Position=UDim2.new(0,64,0,70),BackgroundTransparency=1,
 Text="",TextXAlignment=Enum.TextXAlignment.Left,TextColor3=MUTED,Font=Enum.Font.Code,TextSize=10,Visible=F.playercount},hud)
local memLbl=create("TextLabel",{Size=UDim2.fromOffset(220,14),Position=UDim2.new(0,64,0,86),BackgroundTransparency=1,
 Text="",TextXAlignment=Enum.TextXAlignment.Left,TextColor3=MUTED,Font=Enum.Font.Code,TextSize=10,Visible=F.memShow},hud)
local partsLbl=create("TextLabel",{Size=UDim2.fromOffset(220,14),Position=UDim2.new(0,64,0,102),BackgroundTransparency=1,
 Text="",TextXAlignment=Enum.TextXAlignment.Left,TextColor3=MUTED,Font=Enum.Font.Code,TextSize=10,Visible=F.partsShow},hud)

local graph=create("Frame",{Size=UDim2.fromOffset(120,34),Position=UDim2.new(0,64,0,120),BackgroundColor3=CARD,
 BackgroundTransparency=0.25,BorderSizePixel=0,Visible=F.fpsgraph},hud)
corner(graph,6) stroke(graph,LINE,1,0.4)
local graphBars={}
for i=1,24 do
 local b=create("Frame",{Size=UDim2.new(0,3,0,0),Position=UDim2.new(0,2+(i-1)*4.9,1,0),AnchorPoint=Vector2.new(0,1),
  BackgroundColor3=ACCENT,BorderSizePixel=0},graph)
 graphBars[i]=b
end
local function hitmarker() if not F.hitmarker then return end hitmark.TextTransparency=0 Tween:Create(hitmark,TweenInfo.new(.3),{TextTransparency=1}):Play() end

--==================== CONTROLES ==============================
local pad={w=false,a=false,s=false,d=false,up=false,dn=false}
local aimHold=false

local function holdBtn(parent,text,down,up,size,pos)
 local b=create("TextButton",{Size=UDim2.fromOffset(size,size),Position=pos,AnchorPoint=Vector2.new(0.5,0.5),
  BackgroundColor3=ELEM,BackgroundTransparency=0.15,Text=text,TextColor3=TEXT,Font=Enum.Font.GothamBold,
  TextSize=15,BorderSizePixel=0,AutoButtonColor=false,ZIndex=5},parent)
 corner(b,10) stroke(b,ACCENT,1.5,0.3)
 b.InputBegan:Connect(function(i) if isDown(i) then down() end end)
 b.InputEnded:Connect(function(i) if isDown(i) then up() end end)
 return b
end

local flyPad=create("Frame",{Size=UDim2.fromOffset(168,168),Position=UDim2.new(0,96,1,-96),AnchorPoint=Vector2.new(0.5,0.5),
 BackgroundTransparency=1,Visible=false},hud)
holdBtn(flyPad,"^",function() pad.w=true end,function() pad.w=false end,44,UDim2.new(0.5,0,0.16,0))
holdBtn(flyPad,"<",function() pad.a=true end,function() pad.a=false end,44,UDim2.new(0.16,0,0.5,0))
holdBtn(flyPad,">",function() pad.d=true end,function() pad.d=false end,44,UDim2.new(0.84,0,0.5,0))
holdBtn(flyPad,"v",function() pad.s=true end,function() pad.s=false end,44,UDim2.new(0.5,0,0.84,0))
holdBtn(flyPad,"+",function() pad.up=true end,function() pad.up=false end,36,UDim2.new(1.06,0,0.16,0))
holdBtn(flyPad,"-",function() pad.dn=true end,function() pad.dn=false end,36,UDim2.new(1.06,0,0.84,0))

local aimBtn=create("TextButton",{Size=UDim2.fromOffset(74,74),Position=UDim2.new(1,-54,1,-96),AnchorPoint=Vector2.new(0.5,0.5),
 BackgroundColor3=ACCENT2,BackgroundTransparency=0.1,Text="AIM",TextColor3=TEXT,Font=Enum.Font.GothamBlack,
 TextSize=13,BorderSizePixel=0,AutoButtonColor=false,ZIndex=5},hud)
corner(aimBtn,999) stroke(aimBtn,ACCENT,2,0)
aimBtn.InputBegan:Connect(function(i)
 if isDown(i) then aimHold=true Tween:Create(aimBtn,TweenInfo.new(.12),{Size=UDim2.fromOffset(66,66)}):Play() end
end)
aimBtn.InputEnded:Connect(function(i)
 if isDown(i) then aimHold=false Tween:Create(aimBtn,TweenInfo.new(.12),{Size=UDim2.fromOffset(74,74)}):Play() end
end)

--==================== BOLA Z =================================
local ball=create("TextButton",{Size=UDim2.fromOffset(54,54),Position=UDim2.new(0,18,0,90),BackgroundColor3=ACCENT2,
 Text="Z",TextColor3=TEXT,Font=Enum.Font.GothamBlack,TextSize=20,BorderSizePixel=0,ZIndex=45,AutoButtonColor=false},gui)
corner(ball,999) stroke(ball,ACCENT,2,0)
local ballGrad=create("UIGradient",{Rotation=45,Color=ColorSequence.new(ACCENT,ACCENT2)},ball)
local ring=create("Frame",{Size=UDim2.fromScale(1,1),Position=UDim2.fromScale(0.5,0.5),AnchorPoint=Vector2.new(0.5,0.5),
 BackgroundTransparency=1,ZIndex=44},ball)
corner(ring,999) local ringStroke=stroke(ring,ACCENT,2,0.2)

task.spawn(function()
 while ball.Parent do
  ring.Size=UDim2.fromScale(1,1) ringStroke.Transparency=0.2
  Tween:Create(ring,TweenInfo.new(1.4),{Size=UDim2.fromScale(1.9,1.9)}):Play()
  Tween:Create(ringStroke,TweenInfo.new(1.4),{Transparency=1}):Play()
  Tween:Create(ballGrad,TweenInfo.new(1.4),{Rotation=225}):Play()
  task.wait(1.4)
  ballGrad.Rotation=45
 end
end)

local function openMenu()
 root.Visible=true scale.Scale=0.82 root.Position=UDim2.new(0.5,0,0.5,26)
 Tween:Create(scale,TweenInfo.new(.3,Enum.EasingStyle.Back,Enum.EasingDirection.Out),{Scale=1}):Play()
 Tween:Create(root,TweenInfo.new(.3,Enum.EasingStyle.Back,Enum.EasingDirection.Out),{Position=UDim2.new(0.5,0,0.5,0)}):Play()
end
local function closeMenu()
 Tween:Create(scale,TweenInfo.new(.2,Enum.EasingStyle.Quad,Enum.EasingDirection.In),{Scale=0.82}):Play()
 Tween:Create(root,TweenInfo.new(.2,Enum.EasingStyle.Quad,Enum.EasingDirection.In),{Position=UDim2.new(0.5,0,0.5,26)}):Play()
 task.delay(.2,function() root.Visible=false end)
end

local bDrag,bStart,bPos,bMoved=false,nil,nil,false
ball.InputBegan:Connect(function(i) if isDown(i) then bDrag,bStart,bPos,bMoved=true,i.Position,ball.Position,false end end)
UIS.InputChanged:Connect(function(i)
 if bDrag and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then
  local d=i.Position-bStart
  if d.Magnitude>8 then bMoved=true end
  ball.Position=UDim2.new(bPos.X.Scale,bPos.X.Offset+d.X,bPos.Y.Scale,bPos.Y.Offset+d.Y)
 end
end)
UIS.InputEnded:Connect(function(i)
 if isDown(i) and bDrag then
  bDrag=false
  if not bMoved then if root.Visible then closeMenu() else openMenu() end end
 end
end)
closeBtn.MouseButton1Click:Connect(closeMenu) minBtn.MouseButton1Click:Connect(closeMenu)

--==================== BUSCA ==================================
local searchPage=create("ScrollingFrame",{Size=UDim2.fromScale(1,1),BackgroundTransparency=1,BorderSizePixel=0,ScrollBarThickness=4,
 CanvasSize=UDim2.new(0,0,0,0),AutomaticCanvasSize=Enum.AutomaticSize.Y,ScrollBarImageColor3=ACCENT,Visible=false},content)
create("UIListLayout",{Padding=UDim.new(0,4)},searchPage)
searchBox:GetPropertyChangedSignal("Text"):Connect(function()
 local q=searchBox.Text:lower()
 if q=="" then
  searchPage.Visible=false
  if activeTab then pages[activeTab].Visible=true end
  return
 end
 for _,p in pairs(pages) do p.Visible=false end
 searchPage.Visible=true
 for _,c in ipairs(searchPage:GetChildren()) do if c:IsA("TextButton") then c:Destroy() end end
 for _,r in ipairs(cardReg) do
  if r.title:lower():find(q,1,true) or r.sub:lower():find(q,1,true) then
   local row=create("TextButton",{Size=UDim2.new(1,-4,0,38),BackgroundColor3=CARD,Text="",BorderSizePixel=0,AutoButtonColor=true},searchPage)
   corner(row,7)
   create("TextLabel",{Size=UDim2.new(1,-14,0,14),Position=UDim2.new(0,8,0,5),BackgroundTransparency=1,Text=r.title,
    TextXAlignment=Enum.TextXAlignment.Left,TextColor3=TEXT,Font=Enum.Font.GothamBold,TextSize=10},row)
   create("TextLabel",{Size=UDim2.new(1,-14,0,12),Position=UDim2.new(0,8,0,20),BackgroundTransparency=1,Text=r.sub,
    TextXAlignment=Enum.TextXAlignment.Left,TextColor3=MUTED,Font=Enum.Font.GothamMedium,TextSize=9},row)
   row.MouseButton1Click:Connect(function()
    searchBox.Text="" switchTab(r.page)
    Tween:Create(r.obj,TweenInfo.new(.2),{BackgroundColor3=ACCENT2}):Play()
    task.delay(.35,function() Tween:Create(r.obj,TweenInfo.new(.25),{BackgroundColor3=CARD}):Play() end)
   end)
  end
 end
end)

--==================== RESPONSIVO =============================
local function sizeUI()
 local vp=Cam.ViewportSize
 local w=math.clamp(vp.X*0.97,320,660) local h=math.clamp(vp.Y*0.9,360,580)
 local sw=vp.X<520 and 92 or 112
 root.Size=UDim2.fromOffset(w,h)
 side.Size=UDim2.new(0,sw,1,-96)
 content.Position=UDim2.new(0,sw+16,0,58)
 content.Size=UDim2.new(1,-(sw+26),1,-66)
 userCard.Position=UDim2.new(0,10,1,-52)
end
sizeUI()
Cam:GetPropertyChangedSignal("ViewportSize"):Connect(sizeUI)

local tracerPool={}
if HAS_DRAW then
 for _=1,60 do
  local l=Drawing.new("Line") l.Visible=false l.Thickness=1.5 l.Transparency=0.85 table.insert(tracerPool,l)
 end
end

--==================== LOOPS ==================================
local fps,accEsp,accStats,accTrace,accSlow=0,0,0,0,0

local function updateEsp()
 for _,plr in ipairs(Players:GetPlayers()) do
  local char=plr.Character local h=char and char:FindFirstChild("Head")
  local want=F.esp and h and (plr~=LP or F.espLocal)
  if want then
   if not espData[plr] then buildEsp(plr,char) end
   local d=espData[plr]
   if d then
    local dist=math.floor((Cam.CFrame.Position-h.Position).Magnitude)
    local col=(F.espTarget and plr==locked) and Color3.fromRGB(255,220,120) or espCol()
    d.hl.Enabled=F.box d.hl.FillColor=col d.hl.OutlineColor=col d.hl.FillTransparency=F.chams/100
    d.glow.Enabled=F.espGlow d.glow.Color=col
    d.bg.Enabled=F.names or F.hpbar or F.espTool
    local hum=char:FindFirstChildOfClass("Humanoid")
    local hp=hum and math.floor(hum.Health) or 0
    local maxhp=hum and math.floor(hum.MaxHealth) or 100
    d.txt.Text=F.names and (plr.DisplayName..(F.hpnum and (" "..hp.."/"..maxhp) or "").." ["..dist.."m]") or ""
    d.txt.TextSize=F.espTextSize
    d.hb.Visible=F.hpbar
    d.hf.Size=UDim2.fromScale(math.clamp(hp/math.max(maxhp,1),0,1),1)
    local tool=char:FindFirstChildOfClass("Tool")
    d.tl.Text=F.espTool and (tool and tool.Name or "") or ""
   end
  elseif espData[plr] then clearEsp(plr) end
 end
end

local function updateTracers()
 if not HAS_DRAW then return end
 local i=1
 if F.tracers then
  local from=Vector2.new(Cam.ViewportSize.X/2,Cam.ViewportSize.Y)
  for _,plr in ipairs(Players:GetPlayers()) do
   if i>#tracerPool then break end
   if plr~=LP and plr.Character and plr.Character:FindFirstChild("Head") then
    local sp,on=Cam:WorldToViewportPoint(plr.Character.Head.Position)
    if on then
     local l=tracerPool[i]
     l.From,l.To=from,Vector2.new(sp.X,sp.Y) l.Color,l.Visible=espCol(),true
     i+=1
    end
   end
  end
 end
 for j=i,#tracerPool do tracerPool[j].Visible=false end
end

RunService.RenderStepped:Connect(function(dt)
 fps+=1 accEsp+=dt accStats+=dt accTrace+=dt accSlow+=dt
 fovCircle.Visible=F.aim cross.Visible=F.crosshair
 cH.Visible=F.crossStyle=="Cruz" cV.Visible=F.crossStyle=="Cruz"
 cDot.Visible=F.crossStyle=="Ponto" cRing.Visible=F.crossStyle=="Círculo"
 wm.Visible=F.watermark statsLbl.Visible=F.stats coordLbl.Visible=F.coords
 pcLbl.Visible=F.playercount memLbl.Visible=F.memShow partsLbl.Visible=F.partsShow
 graph.Visible=F.fpsgraph flyPad.Visible=F.fly aimBtn.Visible=F.aim
 thud.Visible=F.targetHud arrow.Visible=F.arrowTarget
 vign.Visible=F.vignette scan.Visible=F.scanlines
 fovStroke.Color=COLORS[F.fovColor] or ACCENT fovStroke.Thickness=F.fovThick
 cross.Size=UDim2.fromOffset(F.crossSize,F.crossSize)
 cH.Size=UDim2.new(1,0,0,F.crossThick) cV.Size=UDim2.new(0,F.crossThick,1,0)
 cH.BackgroundColor3=crCol() cV.BackgroundColor3=crCol() cDot.BackgroundColor3=crCol() cRingS.Color=crCol()

 if F.aim and (aimHold or UIS:IsMouseButtonPressed(Enum.UserInputType.MouseButton2) or UIS:IsKeyDown(Enum.KeyCode.E)) then
  local t=getTarget()
  if t then aimAt(t,math.clamp(F.smooth/100,0.05,1)) end
 end
 if F.lookTarget and locked and validTarget(locked) then
  local part=partOf(locked)
  if part then Cam.CFrame=CFrame.lookAt(Cam.CFrame.Position,part.Position) end
 end
 if F.lockCam and locked and validTarget(locked) then Cam.CameraSubject=locked.Character:FindFirstChildOfClass("Humanoid") end

 if accEsp>=0.066 then accEsp=0 updateEsp() end
 if accTrace>=0.066 then accTrace=0 updateTracers() end

 if accStats>=1 then
  accStats=0
  if F.stats then statsLbl.Text="fps "..fps.." | ping "..math.floor(LP:GetNetworkPing()*1000) end
  if F.playercount then pcLbl.Text="jogadores: "..#Players:GetPlayers().."/"..Players.MaxPlayers end
  if F.memShow then memLbl.Text="memória: "..math.floor(collectgarbage("count")).." kb" end
  if F.partsShow then memLbl.Text="partes: "..#workspace:GetDescendants() end
  if F.fpsgraph then
   local hgt=math.clamp(fps/60,0,1)
   for k=1,#graphBars-1 do graphBars[k].Size=graphBars[k+1].Size end
   graphBars[#graphBars].Size=UDim2.new(0,3,0,math.max(hgt*32,1))
  end
  fps=0
 end

 if accSlow>=0.2 then
  accSlow=0
  if F.coords and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
   local p=LP.Character.HumanoidRootPart.Position
   coordLbl.Text=string.format("X %.0f Y %.0f Z %.0f",p.X,p.Y,p.Z)
  end
  if F.freecam then
   local v=Vector3.zero
   if UIS:IsKeyDown(Enum.KeyCode.W) or pad.w then v+=Cam.CFrame.LookVector end
   if UIS:IsKeyDown(Enum.KeyCode.S) or pad.s then v-=Cam.CFrame.LookVector end
   if UIS:IsKeyDown(Enum.KeyCode.A) or pad.a then v-=Cam.CFrame.RightVector end
   if UIS:IsKeyDown(Enum.KeyCode.D) or pad.d then v+=Cam.CFrame.RightVector end
   if v.Magnitude>0 then Cam.CFrame+=v.Unit*2 end
  end
  if F.targetHud and locked and locked.Character then
   local hum=locked.Character:FindFirstChildOfClass("Humanoid")
   thudName.Text=locked.DisplayName
   if hum then thudFill.Size=UDim2.fromScale(math.clamp(hum.Health/math.max(hum.MaxHealth,1),0,1),1) end
   if F.arrowTarget then
    local part=partOf(locked)
    if part then
     local sp,on=Cam:WorldToViewportPoint(part.Position)
     if on then arrow.Position=UDim2.new(0,sp.X,0,sp.Y-40) arrow.Rotation=0
     else arrow.Position=UDim2.new(0.5,0,0.5,90) end
    end
   end
  elseif F.targetHud then thudName.Text="—" end
  if F.rainbow then
   local c=Color3.fromHSV((tick()%5)/5,0.65,1)
   cH.BackgroundColor3=c cV.BackgroundColor3=c cDot.BackgroundColor3=c
  end
 end
end)
Players.PlayerRemoving:Connect(clearEsp)

RunService.Stepped:Connect(function()
 local char=LP.Character if not char then return end
 local hum=char:FindFirstChildOfClass("Humanoid") local hrp=char:FindFirstChild("HumanoidRootPart")
 if not (hum and hrp) then return end
 local base=F.speed and F.speedVal or 16
 if F.sprintAuto then base=base*2 end
 hum.WalkSpeed=base hum.JumpPower=F.jump and F.jumpVal or 50 hum.UseJumpPower=true
 if F.noclip then
  for _,p in ipairs(char:GetDescendants()) do
   if p:IsA("BasePart") and p.CanCollide and p.Name~="ZayvennHitbox" then p.CanCollide=false end
  end
 end
 if F.fly then
  local v=Vector3.zero
  if UIS:IsKeyDown(Enum.KeyCode.W) or pad.w then v+=Cam.CFrame.LookVector end
  if UIS:IsKeyDown(Enum.KeyCode.S) or pad.s then v-=Cam.CFrame.LookVector end
  if UIS:IsKeyDown(Enum.KeyCode.A) or pad.a then v-=Cam.CFrame.RightVector end
  if UIS:IsKeyDown(Enum.KeyCode.D) or pad.d then v+=Cam.CFrame.RightVector end
  if UIS:IsKeyDown(Enum.KeyCode.Space) or pad.up then v+=Vector3.yAxis end
  if UIS:IsKeyDown(Enum.KeyCode.LeftControl) or pad.dn then v-=Vector3.yAxis end
  if v.Magnitude>0 then v=v.Unit*F.flySpeed end
  hrp.AssemblyLinearVelocity=v
 end
 hrp.Anchored=F.freezeMe
 if F.antiFling then
  local av=hrp.AssemblyAngularVelocity
  if av.Magnitude>40 then hrp.AssemblyAngularVelocity=av.Unit*40 end
 end
 if F.antiVoid then
  if hrp.Position.Y>-50 then lastSafe=hrp.Position end
  if hrp.Position.Y<-100 then hrp.CFrame=CFrame.new(lastSafe+Vector3.new(0,5,0)) end
 end
 if F.hideAcc then
  for _,a in ipairs(char:GetChildren()) do
   if a:IsA("Accessory") and a:FindFirstChildWhichIsA("BasePart") then a.Handle.Transparency=1 end
  end
 end
 if F.hideBody then
  for _,p in ipairs(char:GetDescendants()) do
   if p:IsA("BasePart") and p.Name~="ZayvennHitbox" then p.LocalTransparencyModifier=1 end
  end
 end
 if F.hideFar then
  for _,plr in ipairs(Players:GetPlayers()) do
   if plr~=LP and plr.Character then
    local hr=plr.Character:FindFirstChild("HumanoidRootPart")
    local d=hr and (hr.Position-hrp.Position).Magnitude or 0
    local far=d>F.hideFarDist
    for _,p in ipairs(plr.Character:GetDescendants()) do
     if p:IsA("BasePart") then p.LocalTransparencyModifier=far and 1 or 0 end
    end
   end
  end
 end
end)

task.spawn(function()
 while true do
  task.wait(0.25)
  if F.autoTp and F.tpTarget~="" then
   local p=Players:FindFirstChild(F.tpTarget)
   if p and p.Character and p.Character:FindFirstChild("HumanoidRootPart") and LP.Character then
    LP.Character.HumanoidRootPart.CFrame=p.Character.HumanoidRootPart.CFrame*CFrame.new(0,0,4)
   end
  end
  if F.frozen then
   local p=Players:FindFirstChild(F.frozen)
   local hrp=p and p.Character and p.Character:FindFirstChild("HumanoidRootPart")
   if hrp then hrp.Anchored=true end
  end
  if F.autoFire and F.aim and locked and validTarget(locked) then
   VU:CaptureController() VU:ClickButton1(Vector2.new(Cam.ViewportSize.X/2,Cam.ViewportSize.Y/2)) hitmarker()
  end
 end
end)

task.spawn(function()
 while true do
  task.wait(F.auraDelay)
  if F.killAura and LP.Character then
   local hrp=LP.Character:FindFirstChild("HumanoidRootPart")
   if hrp then
    for _,p in ipairs(Players:GetPlayers()) do
     if p~=LP and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
      if (hrp.Position-p.Character.HumanoidRootPart.Position).Magnitude<=F.auraRange then
       for _,part in ipairs(p.Character:GetDescendants()) do if part:IsA("BasePart") then fireTouch(hrp,part) end end
      end
     end
    end
   end
  end
 end
end)

task.spawn(function()
 while true do
  task.wait(1/math.max(F.clickerCps,1))
  if F.clicker then
   VU:CaptureController() VU:ClickButton1(Vector2.new(Cam.ViewportSize.X/2,Cam.ViewportSize.Y/2)) hitmarker()
  end
 end
end)

task.spawn(function()
 while true do
  task.wait(0.3)
  if F.autojump and LP.Character then
   local hum=LP.Character:FindFirstChildOfClass("Humanoid")
   if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
  end
  if F.bunnyhop and LP.Character then
   local hum=LP.Character:FindFirstChildOfClass("Humanoid")
   if hum and hum:GetState()==Enum.HumanoidStateType.Landed then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
  end
 end
end)

task.spawn(function()
 while true do
  task.wait(0.6)
  if F.collect and LP.Character then
   local hrp=LP.Character:FindFirstChild("HumanoidRootPart")
   if hrp then
    for _,d in ipairs(workspace:GetDescendants()) do
     if d:IsA("BasePart") and (d.Name:lower():find("coin") or d.Name:lower():find("tool") or d.Name:lower():find("chest")) then
      if (d.Position-hrp.Position).Magnitude<45 then fireTouch(hrp,d) end
     end
    end
   end
  end
  if F.economy then
   for _,v in ipairs(workspace:GetChildren()) do
    if v:IsA("Part") and v.Name:find("Zayvenn") then v:Destroy() end
   end
  end
 end
end)

task.spawn(function()
 while true do
  task.wait(0.3)
  if F.platform and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
   local pl=workspace:FindFirstChild("ZayvennPlatform")
   if not pl then
    pl=Instance.new("Part") pl.Name="ZayvennPlatform" pl.Size=Vector3.new(8,1,8)
    pl.Anchored=true pl.Material=Enum.Material.Neon pl.Color=ACCENT pl.Transparency=0.4 pl.CanCollide=true pl.Parent=workspace
   end
   pl.CFrame=CFrame.new(LP.Character.HumanoidRootPart.Position-Vector3.new(0,3.2,0))
  end
 end
end)

task.spawn(function()
 while true do
  task.wait(0.2)
  Lighting.Brightness=F.fullbright and 3 or oldBright
  Lighting.Ambient=F.fullbright and Color3.fromRGB(190,190,190) or oldAmb
  Lighting.OutdoorAmbient=F.fullbright and Color3.fromRGB(190,190,190) or oldOut
  Lighting.FogEnd=F.nofog and 100000 or (F.fogFar or oldFog)
  Lighting.ClockTime=F.timeVal Lighting.GlobalShadows=F.shadows
  Cam.FieldOfView=F.camFov workspace.Gravity=F.grav
  if F.noblur then
   for _,v in ipairs(Lighting:GetChildren()) do
    if v:IsA("BlurEffect") or v:IsA("DepthOfFieldEffect") or v:IsA("SunRaysEffect") then v.Enabled=false end
   end
  end
  for _,b in ipairs(Lighting:GetChildren()) do if b:IsA("BloomEffect") then b.Enabled=F.bloom end end
  local cc=Lighting:FindFirstChild("ZayvennCC")
  if not cc then cc=Instance.new("ColorCorrectionEffect") cc.Name="ZayvennCC" cc.Parent=Lighting end
  cc.Exposure=F.exposure cc.Saturation=F.saturation cc.Contrast=F.contrast
  if F.xray then
   for _,d in ipairs(workspace:GetChildren()) do if d:IsA("BasePart") then d.LocalTransparencyModifier=0.5 end end
  end
  local sky=Lighting:FindFirstChildOfClass("Sky")
  if sky then
   if F.noSky then sky.SkyboxBk="" sky.SkyboxDn="" sky.SkyboxFt="" sky.SkyboxLf="" sky.SkyboxRt="" sky.SkyboxUp="" end
  end
  LP.CameraMode=F.firstPerson and Enum.CameraMode.LockFirstPerson or Enum.CameraMode.Classic
  if F.noAnim and LP.Character then
   local anim=LP.Character:FindFirstChild("Animate")
   if anim then for _,t in ipairs(anim:GetDescendants()) do if t:IsA("Animation") then t.AnimationId="" end end end
  end
 end
end)

UIS.JumpRequest:Connect(function()
 if F.infJump and LP.Character then
  local hum=LP.Character:FindFirstChildOfClass("Humanoid")
  if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
 end
end)
LP.Idled:Connect(function() if F.antiAfk then VU:CaptureController() VU:ClickButton2(Vector2.new()) end end)
LP.OnTeleport:Connect(function(s)
 if s==Enum.TeleportState.Started and F.autoRejoin then task.wait(3) pcall(function() TS:Teleport(game.PlaceId,LP) end) end
end)

local function onChar(char)
 task.wait(0.8)
 if F.autoExec then applyHitbox() end
 local hum=char:FindFirstChildOfClass("Humanoid")
 if hum then
  hum.Died:Connect(function()
   if F.autoRespawn then task.wait(2) pcall(function() LP:LoadCharacter() end) end
  end)
 end
 if F.trail then
  local hrp=char:FindFirstChild("HumanoidRootPart")
  if hrp then
   local a0,a1=Instance.new("Attachment"),Instance.new("Attachment")
   a0.Position=Vector3.new(0,1,0) a1.Position=Vector3.new(0,-1.4,0)
   a0.Parent=hrp a1.Parent=hrp
   local tr=Instance.new("Trail") tr.Attachment0=a0 tr.Attachment1=a1
   tr.Lifetime=0.5 tr.Color=ColorSequence.new(ACCENT) tr.Parent=hrp
  end
 end
end
if LP.Character then task.spawn(function() onChar(LP.Character) end) end
LP.CharacterAdded:Connect(function(c) task.spawn(function() onChar(c) end) end)

Players.PlayerAdded:Connect(function(p)
 if F.alertJoin then toast("entrou: "..p.DisplayName) log("entrou "..p.Name) end
 task.spawn(function()
  local char=p.Character or p.CharacterAdded:Wait()
  local hum=char:WaitForChild("Humanoid",5)
  if hum then hum.Died:Connect(function() deaths+=1 log("morreu "..p.Name) end) end
 end)
end)

UIS.InputBegan:Connect(function(i,gp)
 if gp then return end
 if i.KeyCode==Enum.KeyCode.RightShift then
  if root.Visible then closeMenu() else openMenu() end
 end
end)

refreshList()
task.spawn(function() while true do task.wait(4) if activeTab=="Jogadores" then refreshList() end end end)
switchTab("Principal")
Cam.FieldOfView=F.camFov
setQuality(F.quality)
if HAS_FPS then pcall(setfpscap,F.fpsCap) end
task.delay(1.5,saveCfg)
toast("ZAYVENN V10 carregado")
print("[ZAYVENN V10] ok | file:"..tostring(HAS_FILE).." clip:"..tostring(HAS_CLIP).." draw:"..tostring(HAS_DRAW))
