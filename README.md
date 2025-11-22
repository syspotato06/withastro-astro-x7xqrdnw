// 戀愛防詐小遊戲 (單檔 React component)
// 使用說明：
// - 這是一個可放入任一 React + Tailwind 專案中的單一元件 (React 18)
// - TailwindCSS 需先設定好。若使用 Vite/Next.js，直接把元件放入 pages 或 app
// - 支援分享、儲存分數、逐題反饋 (繁體中文)
// - 目標使用者：新竹工程師（語調偏成熟、實用）


import React, { useState, useEffect } from 'react';


export default function LoveScamGame() {
// 題庫：每題包含情境、選項、正確防詐解釋與分數影響
const questions = [
{
id: 1,
title: '網路認識的對象說他在國外出差，想見面但要先請你幫忙領一筆「保管費」。',
choices: [
{ id: 'a', text: '幫他先付，等他回來再給你禮物作為謝禮', score: -2 },
{ id: 'b', text: '拒絕並建議用安全第三方平台付款', score: 1 },
{ id: 'c', text: '問更多細節後再決定', score: 0 },
],
correct: 'b',
explain: '任何要求你先付錢或提供金流的情況都很可疑。建議透過信譽良好的平台或當面交易，並確認身分。',
},
{
id: 2,
title: '對方自稱公司主管，要求你把履歷寄到私人信箱，並承諾面試高薪職位。',
choices: [
{ id: 'a', text: '寄履歷並提供身分證影本以示誠意', score: -2 },
{ id: 'b', text: '先查公司官網與 HR 聯絡方式再確認', score: 2 },
{ id: 'c', text: '相信對方並約好時間視訊', score: 0 },
],
correct: 'b',
explain: '正規公司通常不會要求私人信箱或過度索取個資。務必以公司官方資訊為準。',
},
{
id: 3,
title: '對方在聊天中暗示要你提供臉部或私密照來證明感情。',
choices: [
{ id: 'a', text: '提供以表誠意', score: -3 },
{ id: 'b', text: '堅決拒絕並保留對話紀錄', score: 2 },
{ id: 'c', text: '先模糊處理再看反應', score: -1 },
],
correct: 'b',
explain: '分享私密影像風險極高，可能被勒索或外流。遇到此類要求應立即停止並求助。',
},
{
id: 4,
title: '對方突然說要送你昂貴禮物，但表示一定要先付國際運費/稅金。',
choices: [
{ id: 'a', text: '付運費換取禮物', score: -2 },
{ id: 'b', text: '要求提供貨運單號與追蹤頁面做驗證', score: 1 },
{ id: 'c', text: '直接索取更詳細的公司資訊', score: 0 },
],
correct: 'b',
explain: '詐騙常用贈禮引誘，沒有真實貨運證明不要付款。',
},
];


const [index, setIndex] = useState(0);
const [score, setScore] = useState(0);
const [answers, setAnswers] = useState({});
const [showResult, setShowResult] = useState(false);
const [name, setName] = useState('工程師');


useEffect(() => {
// 從 localStorage 載入暫存 (若有)
const saved = localStorage.getItem('love-scam-game');
if (saved) {
try {
const parsed = JSON.parse(saved);
if (parsed.score && parsed.index !== undefined) {
setScore(parsed.score);
setIndex(parsed.index);
setAnswers(parsed.answers || {});
}
} catch (e) {
// ignore
}
}
}, []);


useEffect(() => {
// 存檔
}