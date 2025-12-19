import React, { useState } from 'react';
import {
  Plus,
  Trash2,
  Copy,
  Image as ImageIcon,
  User,
  Hash,
  LayoutTemplate,
  Check,
  X,
  Minus,
  RefreshCw,
  Box,
  ChevronDown
} from 'lucide-react';

// サンプル商品カタログデータ
const PRODUCT_CATALOG = [
  { id: 'p1', name: 'Webデザイン基本パック', price: 250000, category: 'デザイン', icon: '🎨', description: 'トップページ + 下層5ページのデザイン', type: 'one-time', defaultQty: 1 },
  { id: 'p2', name: 'ロゴデザイン制作', price: 80000, category: 'デザイン', icon: '✒️', description: '3案提案、修正3回まで', type: 'one-time', defaultQty: 1 },
  { id: 'p4', name: 'フロントエンド実装 (React)', price: 400000, category: '開発', icon: '⚛️', description: 'レスポンシブ対応、アニメーション込み', type: 'one-time', defaultQty: 1 },
  { id: 'p5', name: 'CMS組み込み (WordPress)', price: 150000, category: '開発', icon: '📰', description: 'カスタム投稿タイプ設定', type: 'one-time', defaultQty: 1 },
  { id: 'p6', name: 'サーバー・ドメイン初期設定', price: 30000, category: 'インフラ', icon: '🌐', description: 'SSL証明書取得、DNS設定', type: 'one-time', defaultQty: 1 },
  { id: 'p7', name: 'プロジェクト管理費', price: 50000, category: 'その他', icon: '📁', description: '進行管理、定例ミーティング', type: 'one-time', defaultQty: 1 },
  // サブスク型商品
  { id: 's1', name: '保守・運用サポート', price: 15000, category: '保守', icon: '🛠️', description: '月1回の更新作業、障害対応 (月額)', type: 'monthly', defaultQty: 12 },
  { id: 's2', name: 'サーバー利用料', price: 5000, category: 'インフラ', icon: '☁️', description: 'AWS/Vercel ホスティング費用 (月額)', type: 'monthly', defaultQty: 12 },
  { id: 's3', name: '分析レポート配信', price: 10000, category: 'マーケ', icon: '📊', description: 'アクセス解析レポート送付 (月額)', type: 'monthly', defaultQty: 12 },
];

const EstimateApp = () => {
  // State for estimate data
  const [formData, setFormData] = useState({
    docNumber: 'EST-2025-001',
    issueDate: new Date().toISOString().split('T')[0],
    clientName: '株式会社サンプルクライアント',
    note: '本見積りの内容は概算となります。詳細な仕様決定後に最終見積りを提出いたします。\n月額費用は契約開始月の翌月末より発生いたします。',
    taxRate: 10,
  });

  // 選択された商品のリスト
  const [selectedItems, setSelectedItems] = useState([
    { productId: 'p1', quantity: 1 },
    { productId: 'p4', quantity: 1 },
    { productId: 's1', quantity: 12 },
  ]);

  const [isScreenshotMode, setIsScreenshotMode] = useState(false);
  const [copySuccess, setCopySuccess] = useState(false);

  // Derived calculations
  const calculatedItems = selectedItems.map(item => {
    const product = PRODUCT_CATALOG.find(p => p.id === item.productId);
    return {
      ...product,
      quantity: item.quantity,
      subtotal: product.price * item.quantity,
    };
  });

  // Group items by type
  const oneTimeItems = calculatedItems.filter(item => item.type === 'one-time');
  const monthlyItems = calculatedItems.filter(item => item.type === 'monthly');

  // Calculate totals separately
  const calculateTotal = (items) => {
    const subtotal = items.reduce((acc, item) => acc + item.subtotal, 0);
    const tax = Math.floor(subtotal * (formData.taxRate / 100));
    return { subtotal, tax, total: subtotal + tax };
  };

  const oneTimeTotals = calculateTotal(oneTimeItems);
  const monthlyTotals = calculateTotal(monthlyItems);

  // Helper to get quantity for a product
  const getQuantity = (productId) => {
    const item = selectedItems.find(i => i.productId === productId);
    return item ? item.quantity : 0;
  };

  // Handlers
  const handleInputChange = (e) => {
    const { name, value } = e.target;
    setFormData(prev => ({ ...prev, [name]: value }));
  };

  // 商品を追加または数量更新するメイン関数
  const setProductQuantity = (productId, quantity) => {
    setSelectedItems(prev => {
      const existingItem = prev.find(item => item.productId === productId);
      
      if (existingItem) {
        // 既に選択済みの場合は数量を更新
        return prev.map(item =>
          item.productId === productId ? { ...item, quantity } : item
        );
      } else {
        // 新規追加
        return [...prev, { productId, quantity }];
      }
    });
  };

  const addProductDefault = (product) => {
      const defaultQty = product.defaultQty || 1;
      setProductQuantity(product.id, defaultQty);
  };

  const removeProduct = (productId) => {
    setSelectedItems(prev => prev.filter(item => item.productId !== productId));
  };

  const handleCopyToClipboard = () => {
    const formatSection = (title, items, totals) => {
        if (items.length === 0) return '';
        return `
■ ${title}
--------------------------------------------------
${items.map(item => `・${item.name} x ${item.quantity}
   ¥${item.subtotal.toLocaleString()}`).join('\n')}
--------------------------------------------------
小計: ¥${totals.subtotal.toLocaleString()}
消費税: ¥${totals.tax.toLocaleString()}
${title}合計: ¥${totals.total.toLocaleString()}
`;
    };

    const text = `【概算見積】${formData.docNumber}
クライアント: ${formData.clientName} 様
発行日: ${formData.issueDate}

${formatSection('初期導入費用', oneTimeItems, oneTimeTotals)}
${formatSection('月額ランニング費用', monthlyItems, monthlyTotals)}

備考:
${formData.note}
`;
    navigator.clipboard.writeText(text)
      .then(() => {
        setCopySuccess(true);
        setTimeout(() => setCopySuccess(false), 2000);
      })
      .catch(err => console.error('コピーに失敗しました:', err));
  };

  const toggleScreenshotMode = () => {
    setIsScreenshotMode(!isScreenshotMode);
  };

  const formatCurrency = (num) => {
    return new Intl.NumberFormat('ja-JP', { style: 'currency', currency: 'JPY' }).format(num);
  };

  // Helper component for rendering a table section
  const EstimateSection = ({ title, items, totals, icon: Icon, themeColor }) => (
    <div className="mb-8 last:mb-0">
      <div className={`flex items-center gap-2 mb-3 pb-2 border-b-2 ${themeColor === 'blue' ? 'border-blue-100' : 'border-green-100'}`}>
        <div className={`p-1.5 rounded-lg ${themeColor === 'blue' ? 'bg-blue-100 text-blue-600' : 'bg-green-100 text-green-600'}`}>
            <Icon size={16} />
        </div>
        <h3 className="font-bold text-gray-800 text-sm">{title}</h3>
      </div>
      
      {/* Table Header */}
      <div className="grid grid-cols-12 text-[10px] font-bold text-gray-400 uppercase tracking-wider mb-2 px-2">
          <div className="col-span-6">品目</div>
          <div className="col-span-2 text-center">数量</div>
          <div className="col-span-2 text-right">単価</div>
          <div className="col-span-2 text-right">金額</div>
      </div>

      {/* Rows */}
      {items.map((item) => (
        <div key={item.id} className="group grid grid-cols-12 items-center py-3 border-b border-gray-50 hover:bg-gray-50/50 px-2 rounded transition-colors relative">
          {/* Name */}
          <div className="col-span-6 pr-2">
              <div className="flex items-center gap-3">
                <span className="text-lg opacity-80">{item.icon}</span>
                <div>
                  <div className="font-bold text-gray-800 text-sm">{item.name}</div>
                  <div className="text-[10px] text-gray-400 hidden sm:block">{item.description}</div>
                </div>
              </div>
          </div>

          {/* Quantity (Display Only) */}
          <div className="col-span-2 flex items-center justify-center">
              <span className="font-mono text-sm font-bold text-gray-700">{item.quantity}</span>
          </div>

          {/* Price */}
          <div className="col-span-2 text-right font-mono text-sm text-gray-500">
            {formatCurrency(item.price)}
          </div>

          {/* Subtotal */}
          <div className="col-span-2 text-right font-mono text-sm font-bold text-gray-900">
              {formatCurrency(item.subtotal)}
          </div>

          {/* Delete Button (Optional on hover, for quick removal) */}
          {!isScreenshotMode && (
             <button 
               onClick={() => removeProduct(item.id)}
               className="absolute right-[-12px] top-1/2 -translate-y-1/2 p-2 text-gray-300 hover:text-red-500 hover:bg-red-50 rounded-full opacity-0 group-hover:opacity-100 transition-all"
               title="削除"
             >
               <Trash2 size={16} />
             </button>
          )}
        </div>
      ))}

      {/* Subtotals for this section */}
      <div className="mt-4 flex justify-end">
        <div className="w-64 bg-gray-50/50 p-4 rounded-xl border border-dashed border-gray-200">
            <div className="flex justify-between text-xs text-gray-500 mb-1">
              <span>小計</span>
              <span className="font-mono">{formatCurrency(totals.subtotal)}</span>
            </div>
            <div className="flex justify-between text-xs text-gray-500 mb-2 pb-2 border-b border-gray-200">
              <span>消費税 ({formData.taxRate}%)</span>
              <span className="font-mono">{formatCurrency(totals.tax)}</span>
            </div>
            <div className={`flex justify-between items-baseline font-bold ${themeColor === 'blue' ? 'text-blue-900' : 'text-green-900'}`}>
              <span className="text-sm">{title}計</span>
              <span className="font-mono text-xl">{formatCurrency(totals.total)}</span>
            </div>
        </div>
      </div>
    </div>
  );

  return (
    <div className={`min-h-screen bg-[#F5F5F7] text-gray-900 font-sans pb-20 ${isScreenshotMode ? 'bg-white' : ''}`}>
      
      {/* Styles */}
      <style>{`
        .screenshot-hide {
          display: ${isScreenshotMode ? 'none !important' : ''};
        }
        .screenshot-mode-container {
           max-width: ${isScreenshotMode ? '800px' : ''};
           margin: ${isScreenshotMode ? '0 auto' : ''};
           padding: ${isScreenshotMode ? '40px' : ''};
           box-shadow: ${isScreenshotMode ? 'none' : ''};
           border: ${isScreenshotMode ? 'none' : ''};
        }
        @media print {
          @page { margin: 0; size: auto; }
          body { background: white; -webkit-print-color-adjust: exact; }
          .no-print { display: none !important; }
        }
      `}</style>

      {/* Header (App UI) */}
      <div className="bg-white/80 backdrop-blur-md border-b border-gray-200 px-6 py-4 sticky top-0 z-50 flex items-center justify-between screenshot-hide">
        <div className="flex items-center gap-3">
          <div className="w-8 h-8 bg-black rounded-lg flex items-center justify-center text-white">
            <LayoutTemplate size={18} />
          </div>
          <h1 className="text-lg font-semibold tracking-tight">概算見積メーカー</h1>
        </div>
        <div className="flex items-center gap-4">
             {/* 簡易表示 */}
            {(oneTimeTotals.total > 0) && (
                 <div className="hidden sm:flex flex-col items-end leading-tight">
                    <span className="text-[10px] text-gray-400">初期費用計</span>
                    <span className="text-sm font-bold font-mono">{formatCurrency(oneTimeTotals.total)}</span>
                 </div>
            )}
            {(monthlyTotals.total > 0) && (
                 <div className="hidden sm:flex flex-col items-end leading-tight">
                    <span className="text-[10px] text-green-500">月額費用計</span>
                    <span className="text-sm font-bold font-mono text-green-600">{formatCurrency(monthlyTotals.total)}</span>
                 </div>
            )}
        </div>
      </div>

      <div className="max-w-4xl mx-auto p-4 sm:p-6 space-y-8">

        {/* 1. 基本設定エリア */}
        <section className={`bg-white rounded-3xl p-6 shadow-sm border border-gray-100 transition-all ${isScreenshotMode ? 'hidden' : ''}`}>
           <h2 className="text-sm font-bold text-gray-400 uppercase tracking-wider mb-4 flex items-center gap-2">
             <User size={16} /> 基本情報入力
           </h2>
           <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div className="space-y-4">
                <div>
                  <label className="text-xs font-bold text-gray-500 mb-1 block">クライアント名</label>
                  <input 
                    type="text" 
                    name="clientName"
                    value={formData.clientName}
                    onChange={handleInputChange}
                    className="w-full text-lg font-bold border-b-2 border-gray-100 focus:border-blue-500 outline-none py-1 transition-colors placeholder-gray-300"
                    placeholder="株式会社..."
                  />
                </div>
                <div>
                  <label className="text-xs font-bold text-gray-500 mb-1 block">件名 / 見積番号</label>
                  <div className="flex gap-2">
                     <div className="relative w-full">
                        <Hash size={14} className="absolute left-0 top-1/2 transform -translate-y-1/2 text-gray-400" />
                        <input 
                          type="text" 
                          name="docNumber"
                          value={formData.docNumber}
                          onChange={handleInputChange}
                          className="w-full pl-5 text-sm font-medium border-b border-gray-100 focus:border-blue-500 outline-none py-1 transition-colors"
                        />
                     </div>
                  </div>
                </div>
              </div>
              <div className="space-y-4">
                 <div className="grid grid-cols-2 gap-4">
                    <div>
                      <label className="text-xs font-bold text-gray-500 mb-1 block">発行日</label>
                      <input 
                        type="date" 
                        name="issueDate"
                        value={formData.issueDate}
                        onChange={handleInputChange}
                        className="w-full text-sm font-medium border-b border-gray-100 focus:border-blue-500 outline-none py-1 text-gray-700"
                      />
                    </div>
                    <div>
                      <label className="text-xs font-bold text-gray-500 mb-1 block">消費税率 (%)</label>
                      <input 
                        type="number" 
                        name="taxRate"
                        value={formData.taxRate}
                        onChange={handleInputChange}
                        className="w-full text-sm font-medium border-b border-gray-100 focus:border-blue-500 outline-none py-1 text-gray-700"
                      />
                    </div>
                 </div>
                 <div>
                    <label className="text-xs font-bold text-gray-500 mb-1 block">備考 (初期値)</label>
                    <textarea 
                      name="note"
                      value={formData.note}
                      onChange={handleInputChange}
                      className="w-full text-xs text-gray-600 bg-gray-50 rounded p-2 h-16 outline-none resize-none focus:ring-2 focus:ring-blue-100"
                    />
                 </div>
              </div>
           </div>
        </section>

        {/* 2. 商品選択・数量設定エリア */}
        <section className={`transition-all ${isScreenshotMode ? 'hidden' : ''}`}>
           <h2 className="text-sm font-bold text-gray-400 uppercase tracking-wider mb-4 flex items-center gap-2">
             <Plus size={16} /> 商品を選択・数量設定
           </h2>
           <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3">
             {PRODUCT_CATALOG.map(product => {
               const isMonthly = product.type === 'monthly';
               const currentQty = getQuantity(product.id);
               const isSelected = currentQty > 0;
               // 表示用の数量（選択中はそれ、未選択ならデフォルト）
               const displayQty = isSelected ? currentQty : (product.defaultQty || 1);

               return (
                <div
                  key={product.id}
                  className={`group bg-white rounded-2xl border transition-all text-left flex flex-col justify-between h-full relative overflow-hidden shadow-sm hover:shadow-lg hover:-translate-y-0.5
                    ${isSelected 
                      ? (isMonthly 
                          ? 'border-green-500 ring-1 ring-green-500 bg-green-50/20' 
                          : 'border-blue-500 ring-1 ring-blue-500 bg-blue-50/20') 
                      : 'border-gray-100'
                    }
                  `}
                >
                  {/* Card Content (Click to toggle) */}
                  <div className="p-4 flex-1 cursor-pointer" onClick={() => isSelected ? removeProduct(product.id) : addProductDefault(product)}>
                    <div className="flex justify-between items-start mb-2">
                      <span className="text-2xl">{product.icon}</span>
                      <span className={`text-[10px] font-bold px-2 py-0.5 rounded-full ${
                        isMonthly ? 'bg-green-100 text-green-700' : 'bg-gray-100 text-gray-500'
                      }`}>
                        {isMonthly ? '月額' : '都度'}
                      </span>
                    </div>
                    <div className="font-bold text-sm text-gray-800 leading-tight mb-1">{product.name}</div>
                    <div className="text-[10px] text-gray-400 line-clamp-2 leading-relaxed">{product.description}</div>
                    <div className="mt-2 font-mono text-sm font-bold text-gray-900">{formatCurrency(product.price)}</div>
                  </div>

                  {/* Footer Action Area: [Qty Select] [Add/Delete Button] */}
                  <div className={`px-3 py-2 border-t flex items-center gap-2 ${isSelected ? (isMonthly ? 'bg-green-50/50 border-green-100' : 'bg-blue-50/50 border-blue-100') : 'bg-gray-50/30 border-gray-100'}`}>
                     
                     {/* 左側: 数量選択プルダウン */}
                     <div className={`relative flex-1 rounded-lg border bg-white flex items-center transition-colors
                        ${isSelected 
                           ? 'border-blue-300 hover:border-blue-400' 
                           : 'border-gray-200 hover:border-gray-300'
                        }
                     `}>
                        <div className="pl-2 text-[10px] font-bold text-gray-400 whitespace-nowrap pointer-events-none">数量</div>
                        <select 
                           value={displayQty}
                           onChange={(e) => setProductQuantity(product.id, parseInt(e.target.value))}
                           onClick={(e) => e.stopPropagation()}
                           className="w-full bg-transparent font-mono text-sm font-bold text-gray-800 outline-none py-1.5 pl-1 pr-6 cursor-pointer text-right appearance-none"
                        >
                           {Array.from({ length: 12 }, (_, i) => i + 1).map(num => (
                              <option key={num} value={num}>{num}</option>
                           ))}
                           {[24, 36, 48, 50, 100].map(num => (
                              <option key={num} value={num}>{num}</option>
                           ))}
                        </select>
                        <ChevronDown size={12} className="absolute right-2 top-1/2 -translate-y-1/2 text-gray-400 pointer-events-none" />
                     </div>

                     {/* 右側: 追加/削除ボタン */}
                     <button
                        onClick={(e) => {
                           e.stopPropagation();
                           if (isSelected) {
                              removeProduct(product.id);
                           } else {
                              setProductQuantity(product.id, displayQty);
                           }
                        }}
                        className={`h-9 w-9 flex items-center justify-center rounded-lg transition-all shadow-sm shrink-0
                           ${isSelected 
                              ? 'bg-white text-gray-400 hover:bg-red-50 hover:text-red-500 border border-gray-200 hover:border-red-200' 
                              : (isMonthly 
                                 ? 'bg-green-500 text-white hover:bg-green-600 shadow-green-200' 
                                 : 'bg-blue-600 text-white hover:bg-blue-700 shadow-blue-200')
                           }
                        `}
                        title={isSelected ? "削除" : "追加"}
                     >
                        {isSelected ? <Trash2 size={16} /> : <Plus size={18} />}
                     </button>
                  </div>
                </div>
               );
             })}
           </div>
        </section>

        {/* 3. 見積書プレビュー & 明細エリア */}
        <div className={`relative ${isScreenshotMode ? '' : 'pt-4'}`}>
           {/* ... existing code ... */}
           {/* スクショモード終了ボタン */}
           {isScreenshotMode && (
              <div className="fixed top-4 right-4 z-50 no-print">
                <button 
                  onClick={toggleScreenshotMode}
                  className="bg-black/80 hover:bg-black text-white px-4 py-2 rounded-full flex items-center gap-2 shadow-lg backdrop-blur transition-all"
                >
                  <X size={16} /> 編集に戻る
                </button>
              </div>
           )}

           <div className={`bg-white shadow-xl shadow-gray-200/50 rounded-sm p-8 md:p-12 min-h-[600px] flex flex-col screenshot-mode-container transition-all ${isScreenshotMode ? '' : 'border border-gray-100'}`}>
              
              {/* Header */}
              <div className="flex flex-col md:flex-row justify-between items-start md:items-end mb-12 border-b border-gray-100 pb-6 gap-6">
                <div>
                   <h1 className="text-3xl font-bold text-gray-900 mb-2">御見積書</h1>
                   <div className="flex items-center gap-4 text-sm text-gray-500">
                     <span className="font-mono bg-gray-50 px-2 py-0.5 rounded">{formData.docNumber}</span>
                     <span>{formData.issueDate}</span>
                   </div>
                </div>
                <div className="w-full md:w-auto">
                   <div className="text-xl md:text-2xl font-bold text-gray-900 border-b-2 border-gray-900 pb-1 mb-1 inline-block min-w-[200px]">
                     {formData.clientName} <span className="text-sm font-normal text-gray-500 ml-1">御中</span>
                   </div>
                </div>
              </div>

              {/* Items List Split by Type */}
              <div className="flex-1">
                {(oneTimeItems.length === 0 && monthlyItems.length === 0) ? (
                  <div className="py-20 text-center border-2 border-dashed border-gray-100 rounded-xl bg-gray-50/50">
                    <p className="text-gray-400 text-sm font-medium">商品が選択されていません</p>
                    <p className="text-gray-300 text-xs mt-1">上のリストから商品を追加してください</p>
                  </div>
                ) : (
                  <>
                    {/* 初期費用セクション */}
                    {oneTimeItems.length > 0 && (
                      <EstimateSection 
                        title="初期導入費用" 
                        items={oneTimeItems} 
                        totals={oneTimeTotals} 
                        icon={Box}
                        themeColor="blue"
                      />
                    )}

                    {/* 月額費用セクション */}
                    {monthlyItems.length > 0 && (
                      <EstimateSection 
                        title="月額ランニング費用" 
                        items={monthlyItems} 
                        totals={monthlyTotals} 
                        icon={RefreshCw}
                        themeColor="green"
                      />
                    )}
                  </>
                )}
              </div>

              {/* Footer / Notes */}
              <div className="mt-12 pt-6 border-t border-gray-100">
                 <h4 className="text-[10px] font-bold text-gray-400 uppercase tracking-wider mb-2">備考</h4>
                 <p className="text-xs text-gray-500 leading-relaxed whitespace-pre-wrap bg-gray-50 p-4 rounded-lg border border-transparent">
                   {formData.note}
                 </p>
              </div>

              {/* Branding Footer */}
              <div className="mt-12 text-center border-t border-gray-50 pt-6">
                <p className="text-xs text-gray-400 font-medium">Design Studio Inc.</p>
              </div>

           </div>

           {/* Actions Bar (Floating or Static) */}
           <div className={`mt-6 flex flex-col sm:flex-row gap-3 justify-end screenshot-hide ${calculatedItems.length === 0 ? 'opacity-50 pointer-events-none' : ''}`}>
             
             <button
               onClick={toggleScreenshotMode}
               className="flex-1 sm:flex-none py-3 px-6 bg-white border border-gray-200 text-gray-700 rounded-xl shadow-sm hover:shadow-md hover:bg-gray-50 transition-all flex items-center justify-center gap-2 font-bold text-sm"
             >
               <ImageIcon size={18} />
               <span>プレビュー確認</span>
             </button>

             <button
               onClick={handleCopyToClipboard}
               className={`flex-1 sm:flex-none py-3 px-6 rounded-xl shadow-lg shadow-blue-500/20 transition-all flex items-center justify-center gap-2 font-bold text-sm text-white ${
                 copySuccess ? 'bg-green-500 hover:bg-green-600' : 'bg-blue-600 hover:bg-blue-700 hover:-translate-y-0.5'
               }`}
             >
               {copySuccess ? <Check size={18} /> : <Copy size={18} />}
               <span>{copySuccess ? 'コピー完了！' : 'テキストをコピー'}</span>
             </button>

           </div>
        </div>

      </div>
    </div>
  );
};

export default EstimateApp;
