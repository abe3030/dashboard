"""
IAIMS — Intelligent Automated Inventory Management System
Group 2 | COIT20254 | CQUniversity
"""

import streamlit as st
import sqlite3
import pandas as pd
import plotly.express as px
import plotly.graph_objects as go
from datetime import datetime, date, timedelta
import numpy as np
from sklearn.linear_model import LinearRegression
import random
import os

DB_PATH = os.path.join(os.path.dirname(__file__), "iaims.db")

# ─────────────────────────────────────────────
#  STORE SETTINGS — change these for your live store
# ─────────────────────────────────────────────
STORE_NAME = "Clayton Mart"
STORE_LOCATION = "Clayton, Melbourne VIC, Australia"
STORE_CURRENCY_CODE = "AUD"
STORE_CURRENCY_SYMBOL = "$"
STORE_STAFF_DEFAULT = "Clayton Mart Staff"

def money(amount: float) -> str:
    """Format currency consistently across POS, inventory, and reports."""
    return f"{STORE_CURRENCY_CODE} {STORE_CURRENCY_SYMBOL}{amount:,.2f}"

# ─────────────────────────────────────────────
#  DATABASE
# ─────────────────────────────────────────────

def get_conn():
    return sqlite3.connect(DB_PATH, check_same_thread=False)


def init_db():
    conn = get_conn()
    conn.executescript("""
    CREATE TABLE IF NOT EXISTS products (
        product_id   INTEGER PRIMARY KEY AUTOINCREMENT,
        barcode      TEXT    UNIQUE NOT NULL,
        name         TEXT    NOT NULL,
        category     TEXT    NOT NULL,
        unit         TEXT    NOT NULL,
        price        REAL    NOT NULL,
        reorder_level INTEGER NOT NULL,
        reorder_qty  INTEGER NOT NULL,
        supplier     TEXT    NOT NULL
    );

    CREATE TABLE IF NOT EXISTS batches (
        batch_id      INTEGER PRIMARY KEY AUTOINCREMENT,
        product_id    INTEGER NOT NULL,
        batch_code    TEXT    NOT NULL,
        quantity      INTEGER NOT NULL,
        expiry_date   TEXT    NOT NULL,
        received_date TEXT    NOT NULL,
        FOREIGN KEY (product_id) REFERENCES products(product_id)
    );

    CREATE TABLE IF NOT EXISTS transactions (
        txn_id         INTEGER PRIMARY KEY AUTOINCREMENT,
        served_by      TEXT NOT NULL,
        total_amount   REAL NOT NULL DEFAULT 0,
        total_discount REAL NOT NULL DEFAULT 0,
        created_at     TEXT NOT NULL
    );

    CREATE TABLE IF NOT EXISTS sale_items (
        item_id      INTEGER PRIMARY KEY AUTOINCREMENT,
        txn_id       INTEGER NOT NULL,
        product_id   INTEGER NOT NULL,
        batch_id     INTEGER NOT NULL,
        quantity     INTEGER NOT NULL,
        unit_price   REAL    NOT NULL,
        discount_pct REAL    NOT NULL DEFAULT 0,
        final_price  REAL    NOT NULL,
        sale_date    TEXT    NOT NULL,
        FOREIGN KEY (txn_id)     REFERENCES transactions(txn_id),
        FOREIGN KEY (product_id) REFERENCES products(product_id),
        FOREIGN KEY (batch_id)   REFERENCES batches(batch_id)
    );

    CREATE TABLE IF NOT EXISTS purchase_orders (
        order_id    INTEGER PRIMARY KEY AUTOINCREMENT,
        product_id  INTEGER NOT NULL,
        quantity    INTEGER NOT NULL,
        supplier    TEXT    NOT NULL,
        status      TEXT    NOT NULL DEFAULT 'Sent',
        created_at  TEXT    NOT NULL,
        FOREIGN KEY (product_id) REFERENCES products(product_id)
    );

    CREATE TABLE IF NOT EXISTS alerts (
        alert_id   INTEGER PRIMARY KEY AUTOINCREMENT,
        product_id INTEGER,
        alert_type TEXT NOT NULL,
        message    TEXT NOT NULL,
        created_at TEXT NOT NULL,
        resolved   INTEGER DEFAULT 0
    );
    """)
    conn.commit()
    conn.close()


def is_populated():
    """The app is usable only when products AND positive stock batches exist.

    On Streamlit Cloud or other live hosts, an old/partial iaims.db file may
    exist with products but no stock. Checking batches prevents the POS from
    showing 0 units for every item.
    """
    conn = get_conn()
    product_count = conn.execute("SELECT COUNT(*) FROM products").fetchone()[0]
    positive_stock = conn.execute(
        "SELECT COALESCE(SUM(quantity),0) FROM batches WHERE quantity > 0"
    ).fetchone()[0]
    conn.close()
    return product_count > 0 and positive_stock > 0


# ─────────────────────────────────────────────
#  SIMULATED DATA
# ─────────────────────────────────────────────

PRODUCTS_SEED = [
    # barcode, name, category, unit, realistic AUD price, reorder_level, reorder_qty, Melbourne-based supplier
    ("BC001", "Engine Oil 5W-30",      "Lubricants",  "Litre",  34.99, 20, 40, "Repco Clayton"),
    ("BC002", "Coolant 50/50",         "Lubricants",  "Litre",  17.99, 15, 30, "Burson Auto Parts Clayton"),
    ("BC003", "Transmission Fluid",    "Lubricants",  "Litre",  24.99, 10, 20, "Autobarn Chadstone"),
    ("BC004", "Red Bull 250ml",        "Beverages",   "Can",     3.50, 48, 96, "Metcash Melbourne"),
    ("BC005", "Pepsi 600ml",           "Beverages",   "Bottle",  4.20, 60,120, "Asahi Lifestyle Beverages Melbourne"),
    ("BC006", "Mount Franklin Water 1.5L", "Beverages", "Bottle",  3.20, 72,144, "Coca-Cola Europacific Partners Moorabbin"),
    ("BC007", "Iced Coffee 500ml",     "Beverages",   "Bottle",  4.80, 36, 72, "PFD Food Services Knoxfield"),
    ("BC008", "Smith's Original Chips 90g", "Snacks", "Bag",     3.80, 36, 72, "Campbell's Snacks Melbourne"),
    ("BC009", "Snickers 44g",          "Snacks",      "Bar",     2.50, 48, 96, "Mars Wrigley Melbourne"),
    ("BC010", "Cadbury Favourites 265g", "Snacks",    "Box",    14.00, 10, 20, "Mondelez Australia Ringwood"),
    ("BC011", "Butter Croissant",      "Bakery",      "Piece",   3.50, 24, 48, "Noisette Bakery Bentleigh"),
    ("BC012", "Chicken Wrap",          "Bakery",      "Piece",   9.50, 20, 40, "Délidoor Melbourne"),
    ("BC013", "Windshield Fluid 1L",   "Car Care",    "Bottle",  6.99, 12, 24, "Supercheap Auto Chadstone"),
    ("BC014", "Air Freshener Pine",    "Car Care",    "Piece",   5.99, 18, 36, "Repco Clayton"),
    ("BC015", "Tyre Pressure Gauge",   "Car Care",    "Piece",  16.99,  8, 16, "Burson Auto Parts Clayton"),
    ("BC016", "Marlboro Red 20s",      "Tobacco",     "Pack",   52.00, 40, 80, "Tobacco Wholesalers Victoria"),
    ("BC017", "Panadol 10 Tablets",    "Pharmacy",    "Pack",    4.50, 20, 40, "Sigma Healthcare Clayton"),
    ("BC018", "Dettol Sanitizer 100ml","Pharmacy",    "Bottle",  4.99, 24, 48, "API Healthcare Melbourne"),
    ("BC019", "Nivea Sunscreen SPF50", "Pharmacy",    "Bottle", 15.99, 10, 20, "Sigma Healthcare Clayton"),
    ("BC020", "Extra Chewing Gum 14pc", "Snacks",     "Pack",    3.00, 48, 96, "Mars Wrigley Melbourne"),
]

# Default batch expiry windows (days from today) per category
EXPIRY_WINDOWS = {
    "Lubricants": [180, 365],
    "Beverages":  [30, 90, 180],
    "Snacks":     [20, 60, 120],
    "Bakery":     [2, 4],
    "Car Care":   [365, 730],
    "Tobacco":    [180, 365],
    "Pharmacy":   [60, 180, 365],
}

# Products that will also get a near-expiry batch for demo purposes
NEAR_EXPIRY_BARCODES = {"BC004","BC005","BC006","BC008","BC011","BC012","BC017"}


def reset_demo_data():
    """Clear all demo records and rebuild a clean database."""
    conn = get_conn()
    conn.executescript("""
        DELETE FROM sale_items;
        DELETE FROM transactions;
        DELETE FROM purchase_orders;
        DELETE FROM alerts;
        DELETE FROM batches;
        DELETE FROM products;
        DELETE FROM sqlite_sequence WHERE name IN (
            'products','batches','transactions','sale_items','purchase_orders','alerts'
        );
    """)
    conn.commit()
    conn.close()

def ensure_live_stock(min_units: int = 25):
    """Guarantee every product has stock available for POS demos.

    Historical simulated sales can drain some products. This tops up each SKU
    after the demo history is generated so the live POS never starts at 0 units.
    """
    conn = get_conn()
    c = conn.cursor()
    today = date.today()
    products = c.execute("SELECT product_id, barcode FROM products").fetchall()
    for pid, barcode in products:
        stock = c.execute(
            "SELECT COALESCE(SUM(quantity),0) FROM batches WHERE product_id=? AND quantity>0",
            (pid,),
        ).fetchone()[0]
        if stock < min_units:
            top_up_qty = min_units - int(stock)
            c.execute(
                """INSERT INTO batches (product_id,batch_code,quantity,expiry_date,received_date)
                   VALUES (?,?,?,?,?)""",
                (
                    pid,
                    f"LIVE-{barcode}-{datetime.now().strftime('%Y%m%d%H%M%S')}",
                    top_up_qty,
                    (today + timedelta(days=180)).isoformat(),
                    today.isoformat(),
                ),
            )
    conn.commit()
    conn.close()

def sync_seed_products():
    """Update existing demo products with the latest Clayton Mart prices and suppliers.

    This means you do not need to delete iaims.db just to see updated names,
    AUD prices, or Melbourne supplier details after changing PRODUCTS_SEED.
    """
    conn = get_conn()
    c = conn.cursor()
    for barcode, name, category, unit, price, rl, rq, supplier in PRODUCTS_SEED:
        c.execute(
            """UPDATE products
               SET name=?, category=?, unit=?, price=?, reorder_level=?, reorder_qty=?, supplier=?
               WHERE barcode=?""",
            (name, category, unit, price, rl, rq, supplier, barcode),
        )
    conn.commit()
    conn.close()

def generate_data():
    conn = get_conn()
    c = conn.cursor()
    today = date.today()
    random.seed(42)

    # ── Insert products + batches ─────────────────────────
    for barcode, name, category, unit, price, rl, rq, supplier in PRODUCTS_SEED:
        c.execute("""INSERT OR IGNORE INTO products
                     (barcode,name,category,unit,price,reorder_level,reorder_qty,supplier)
                     VALUES (?,?,?,?,?,?,?,?)""",
                  (barcode, name, category, unit, price, rl, rq, supplier))
        pid = c.execute("SELECT product_id FROM products WHERE barcode=?", (barcode,)).fetchone()[0]

        windows = EXPIRY_WINDOWS.get(category, [90, 180])
        for i, days in enumerate(windows):
            batch_code = f"BCH-{barcode}-{i+1:02d}"
            expiry = (today + timedelta(days=days)).isoformat()
            received = (today - timedelta(days=random.randint(5, 30))).isoformat()
            qty = random.randint(8, 30) if i == 0 else random.randint(20, 50)
            c.execute("""INSERT INTO batches (product_id,batch_code,quantity,expiry_date,received_date)
                         VALUES (?,?,?,?,?)""", (pid, batch_code, qty, expiry, received))

        # Near-expiry demo batch
        if barcode in NEAR_EXPIRY_BARCODES:
            ne_days = random.randint(1, 7)
            batch_code = f"BCH-{barcode}-NE"
            expiry = (today + timedelta(days=ne_days)).isoformat()
            received = (today - timedelta(days=55)).isoformat()
            qty = random.randint(4, 12)
            c.execute("""INSERT INTO batches (product_id,batch_code,quantity,expiry_date,received_date)
                         VALUES (?,?,?,?,?)""", (pid, batch_code, qty, expiry, received))

    # ── Historical sales — 90 days ────────────────────────
    product_rows = c.execute("SELECT product_id, price FROM products").fetchall()

    for day_offset in range(90, 0, -1):
        sale_date = today - timedelta(days=day_offset)
        dow = sale_date.weekday()
        day_mult = 1.5 if dow >= 4 else 1.0   # weekend boost

        n_txns = int(random.randint(10, 22) * day_mult)
        for _ in range(n_txns):
            items = random.sample(product_rows, random.randint(1, 4))
            c.execute("""INSERT INTO transactions (served_by,total_amount,total_discount,created_at)
                         VALUES (?,0,0,?)""", ("System", sale_date.isoformat()))
            txn_id = c.lastrowid
            txn_total = txn_disc = 0

            for pid, price in items:
                qty = random.randint(1, 3)
                batch = c.execute("""SELECT batch_id FROM batches
                                     WHERE product_id=? AND quantity>=?
                                     ORDER BY expiry_date ASC LIMIT 1""",
                                  (pid, qty)).fetchone()
                if not batch:
                    continue
                bid = batch[0]
                c.execute("UPDATE batches SET quantity=quantity-? WHERE batch_id=?", (qty, bid))
                line_total = price * qty
                c.execute("""INSERT INTO sale_items
                             (txn_id,product_id,batch_id,quantity,unit_price,
                              discount_pct,final_price,sale_date)
                             VALUES (?,?,?,?,?,0,?,?)""",
                          (txn_id, pid, bid, qty, price, line_total, sale_date.isoformat()))
                txn_total += line_total

            c.execute("UPDATE transactions SET total_amount=?,total_discount=? WHERE txn_id=?",
                      (txn_total, txn_disc, txn_id))

    conn.commit()
    conn.close()


# ─────────────────────────────────────────────
#  BUSINESS ENGINES
# ─────────────────────────────────────────────

def get_discount(days_to_expiry: int):
    """Return (discount_pct, label) based on days remaining."""
    if days_to_expiry < 0:
        return 0, "Expired — remove from shelf"
    if days_to_expiry <= 2:
        return 60, "60% OFF"
    if days_to_expiry <= 6:
        return 40, "40% OFF"
    if days_to_expiry <= 14:
        return 25, "25% OFF"
    if days_to_expiry <= 30:
        return 10, "10% OFF"
    return 0, "Full Price"


def get_total_stock(product_id: int) -> int:
    conn = get_conn()
    row = conn.execute(
        "SELECT COALESCE(SUM(quantity),0) FROM batches WHERE product_id=? AND quantity>0",
        (product_id,)).fetchone()
    conn.close()
    return int(row[0])


def trigger_replenishment(product_id: int) -> str | None:
    """Check stock vs reorder level; fire purchase order if needed. Returns message or None."""
    conn = get_conn()
    c = conn.cursor()
    stock = get_total_stock(product_id)
    row = c.execute(
        "SELECT reorder_level, reorder_qty, supplier, name FROM products WHERE product_id=?",
        (product_id,)).fetchone()
    if not row:
        conn.close()
        return None
    reorder_level, reorder_qty, supplier, name = row

    if stock <= reorder_level:
        existing = c.execute(
            """SELECT COUNT(*) FROM purchase_orders
               WHERE product_id=? AND status='Sent'
               AND date(created_at)=date('now')""", (product_id,)).fetchone()[0]
        if existing == 0:
            c.execute(
                """INSERT INTO purchase_orders (product_id,quantity,supplier,status,created_at)
                   VALUES (?,?,?,'Sent',?)""",
                (product_id, reorder_qty, supplier, datetime.now().isoformat()))
            c.execute(
                """INSERT INTO alerts (product_id,alert_type,message,created_at)
                   VALUES (?,?,?,?)""",
                (product_id, "Replenishment",
                 f"Auto-order sent to {supplier}: {reorder_qty} units of {name}",
                 datetime.now().isoformat()))
            conn.commit()
            conn.close()
            return f"Auto-order sent to {supplier} — {reorder_qty} units of {name}"
    conn.commit()
    conn.close()
    return None


def process_fefo(product_id: int, qty_needed: int, unit_price: float):
    """
    FEFO depletion: oldest batch first.
    Returns (sale_lines, unfulfilled_qty)
    """
    conn = get_conn()
    c = conn.cursor()
    today = date.today()

    batches = c.execute(
        """SELECT batch_id, batch_code, quantity, expiry_date
           FROM batches WHERE product_id=? AND quantity>0
           ORDER BY expiry_date ASC""", (product_id,)).fetchall()

    remaining = qty_needed
    lines = []

    for bid, bcode, bqty, exp_str in batches:
        if remaining <= 0:
            break
        exp_date = date.fromisoformat(exp_str)
        days_left = (exp_date - today).days
        if days_left < 0:
            continue  # never sell expired stock

        disc_pct, disc_label = get_discount(days_left)
        take = min(remaining, bqty)
        final_unit = unit_price * (1 - disc_pct / 100)
        line_total = final_unit * take
        disc_saved = unit_price * (disc_pct / 100) * take

        lines.append({
            "batch_id":     bid,
            "batch_code":   bcode,
            "quantity":     take,
            "unit_price":   unit_price,
            "discount_pct": disc_pct,
            "discount_label": disc_label,
            "final_price":  line_total,
            "discount_saved": disc_saved,
            "days_to_expiry": days_left,
            "expiry_date":  exp_str,
        })

        c.execute("UPDATE batches SET quantity=quantity-? WHERE batch_id=?", (take, bid))
        remaining -= take

    conn.commit()
    conn.close()
    return lines, remaining


# ─────────────────────────────────────────────
#  PAGE CONFIG
# ─────────────────────────────────────────────

st.set_page_config(
    page_title="IAIMS",
    page_icon="⛽",
    layout="wide",
    initial_sidebar_state="collapsed",
)

st.markdown("""
<style>
[data-testid="stAppViewContainer"] {background: #f7f8fa;}
.kpi-box {
    background: white; border-radius: 12px; padding: 18px 20px;
    border: 1px solid #e8eaed; text-align: center;
}
.kpi-label {font-size: 12px; color: #6c757d; text-transform: uppercase;
             letter-spacing: .5px; margin-bottom: 4px;}
.kpi-value {font-size: 28px; font-weight: 600; color: #1a1a2e;}
.kpi-sub   {font-size: 11px; color: #adb5bd; margin-top: 4px;}
.badge-ok       {background:#d4edda;color:#155724;padding:2px 8px;border-radius:10px;font-size:12px;}
.badge-low      {background:#fff3cd;color:#856404;padding:2px 8px;border-radius:10px;font-size:12px;}
.badge-critical {background:#f8d7da;color:#721c24;padding:2px 8px;border-radius:10px;font-size:12px;}
.fefo-badge {background:#e8f4fd;color:#0c63e4;padding:3px 10px;border-radius:8px;font-size:12px;}
</style>
""", unsafe_allow_html=True)

# ── Bootstrap ──────────────────────────────────────────────────────────────────
init_db()
if not is_populated():
    with st.spinner("🔧 First-time setup: generating simulated data…"):
        reset_demo_data()
        generate_data()
        sync_seed_products()
        ensure_live_stock()
else:
    sync_seed_products()
    ensure_live_stock()

# Session state
if "cart" not in st.session_state:
    st.session_state.cart = []

# ── Header ─────────────────────────────────────────────────────────────────────
col_h1, col_h2 = st.columns([3, 1])
col_h1.markdown(f"## ⛽ {STORE_NAME} — Intelligent Automated Inventory Management")
col_h1.markdown(f"*{STORE_LOCATION} &nbsp;·&nbsp; Group 2 — COIT20254*")
col_h2.markdown(f"<div style='text-align:right;padding-top:10px'>"
                f"<span style='background:#d4edda;color:#155724;padding:5px 12px;"
                f"border-radius:12px;font-size:13px;'>🟢 Live System &nbsp; {date.today().strftime('%d %b %Y')}"
                f"</span></div>", unsafe_allow_html=True)
st.divider()

# ── Tabs ───────────────────────────────────────────────────────────────────────
tab1, tab2, tab3, tab4, tab5 = st.tabs([
    "🧾  POS Terminal",
    "📦  Inventory",
    "🧠  Admin Intelligence",
    "⚠️  Expiry & Compliance",
    "📊  Reports & Analytics",
])


# ══════════════════════════════════════════════════════════════════════════════
#  TAB 1 ── POS BILLING TERMINAL
# ══════════════════════════════════════════════════════════════════════════════
with tab1:
    st.subheader("Point of Sale — Billing Terminal")
    st.caption("Scan product barcodes below. FEFO logic automatically depletes the oldest batch first.")

    col_scan, col_cart = st.columns([1, 1], gap="large")

    # ── Scan panel ──────────────────────────────────────────────────────────
    with col_scan:
        st.markdown("**Scan / Enter Barcode**")
        barcode_in = st.text_input("Barcode", placeholder="e.g. BC004",
                                   label_visibility="collapsed", key="bc_input")
        qty_in = st.number_input("Quantity", min_value=1, max_value=999, value=1)
        employee = st.text_input("Served by", value=STORE_STAFF_DEFAULT)

        btn_add, btn_clear = st.columns(2)
        add_clicked   = btn_add.button("➕ Add to Cart", type="primary",  use_container_width=True)
        clear_clicked = btn_clear.button("🗑️ Clear Cart",                 use_container_width=True)

        if clear_clicked:
            st.session_state.cart = []
            st.rerun()

        if add_clicked and barcode_in:
            conn = get_conn()
            row = conn.execute(
                "SELECT product_id,name,price,unit FROM products WHERE barcode=?",
                (barcode_in.strip().upper(),)).fetchone()
            conn.close()

            if not row:
                st.error(f"❌ Barcode not found: **{barcode_in}**")
            else:
                pid, pname, price, unit = row
                stock = get_total_stock(pid)

                if stock < qty_in:
                    st.error(f"⚠️ Only {stock} {unit} in stock. Cannot add {qty_in}.")
                else:
                    # Peek at FEFO batch for discount preview
                    conn2 = get_conn()
                    oldest = conn2.execute(
                        """SELECT expiry_date FROM batches
                           WHERE product_id=? AND quantity>0
                           ORDER BY expiry_date ASC LIMIT 1""", (pid,)).fetchone()
                    conn2.close()

                    today = date.today()
                    days_left = (date.fromisoformat(oldest[0]) - today).days if oldest else 999
                    disc_pct, disc_label = get_discount(days_left)

                    existing_idx = next(
                        (i for i, x in enumerate(st.session_state.cart) if x["product_id"] == pid),
                        None)
                    item = {
                        "product_id":  pid,
                        "barcode":     barcode_in.strip().upper(),
                        "name":        pname,
                        "unit_price":  price,
                        "quantity":    qty_in,
                        "discount_pct":  disc_pct,
                        "discount_label": disc_label,
                        "days_to_expiry": days_left,
                        "unit":        unit,
                    }
                    if existing_idx is not None:
                        st.session_state.cart[existing_idx]["quantity"] += qty_in
                    else:
                        st.session_state.cart.append(item)

                    msg = f"✅ Added **{pname}** × {qty_in}"
                    if disc_pct > 0:
                        msg += f" &nbsp; 🏷️ **{disc_label}** auto-applied (expires in {days_left}d)"
                    st.success(msg)

        # Product reference
        with st.expander("📋 Barcode Reference Card"):
            conn = get_conn()
            ref = pd.read_sql_query(
                "SELECT barcode,name,category,price,unit FROM products ORDER BY category,name", conn)
            conn.close()
            st.dataframe(ref, hide_index=True, use_container_width=True)

    # ── Cart panel ──────────────────────────────────────────────────────────
    with col_cart:
        st.markdown("**Current Cart**")

        if not st.session_state.cart:
            st.info("Cart is empty. Scan a product to begin.")
        else:
            total_gross = total_net = total_disc = 0

            for i, item in enumerate(st.session_state.cart):
                gross = item["unit_price"] * item["quantity"]
                net   = item["unit_price"] * (1 - item["discount_pct"]/100) * item["quantity"]
                disc  = gross - net
                total_gross += gross
                total_net   += net
                total_disc  += disc

                with st.container(border=True):
                    c1, c2 = st.columns([4, 1])
                    c1.markdown(
                        f"**{item['name']}**  \n"
                        f"{item['quantity']} {item['unit']} × "
                        f"{money(item['unit_price']*(1-item['discount_pct']/100))} = "
                        f"**{money(net)}**")
                    if item["discount_pct"] > 0:
                        c1.markdown(
                            f"<span class='fefo-badge'>🏷️ {item['discount_label']} — "
                            f"expires in {item['days_to_expiry']}d (FEFO batch)</span>",
                            unsafe_allow_html=True)
                    if c2.button("✕", key=f"rm_{i}"):
                        st.session_state.cart.pop(i)
                        st.rerun()

            st.divider()
            c_g, c_d, c_n = st.columns(3)
            c_g.metric("Gross Total",  money(total_gross))
            c_d.metric("Discounts",    f"- {money(total_disc)}")
            c_n.metric("Net Payable",  money(total_net))

            if st.button("✅  Complete Sale & Process", type="primary", use_container_width=True):
                conn = get_conn()
                c = conn.cursor()
                c.execute(
                    """INSERT INTO transactions (served_by,total_amount,total_discount,created_at)
                       VALUES (?,0,0,?)""",
                    (employee, datetime.now().isoformat()))
                txn_id = c.lastrowid
                conn.commit()
                conn.close()

                actual_total = actual_disc = 0
                replenishment_msgs = []
                today = date.today()

                for item in st.session_state.cart:
                    lines, unfulfilled = process_fefo(
                        item["product_id"], item["quantity"], item["unit_price"])

                    conn2 = get_conn()
                    c2 = conn2.cursor()
                    for ln in lines:
                        c2.execute(
                            """INSERT INTO sale_items
                               (txn_id,product_id,batch_id,quantity,unit_price,
                                discount_pct,final_price,sale_date)
                               VALUES (?,?,?,?,?,?,?,?)""",
                            (txn_id, item["product_id"], ln["batch_id"],
                             ln["quantity"], ln["unit_price"],
                             ln["discount_pct"], ln["final_price"], today.isoformat()))
                        actual_total += ln["final_price"]
                        actual_disc  += ln["discount_saved"]
                    conn2.commit()
                    conn2.close()

                    msg = trigger_replenishment(item["product_id"])
                    if msg:
                        replenishment_msgs.append(msg)

                conn3 = get_conn()
                conn3.execute(
                    "UPDATE transactions SET total_amount=?,total_discount=? WHERE txn_id=?",
                    (actual_total, actual_disc, txn_id))
                conn3.commit()
                conn3.close()

                st.success(f"✅ Transaction #{txn_id} complete — **{money(actual_total)}**")
                if actual_disc > 0:
                    st.info(f"💚 Customer saved **{money(actual_disc)}** through smart expiry discounts!")
                for m in replenishment_msgs:
                    st.warning(f"🔄 {m}")

                st.session_state.cart = []
                st.rerun()


# ══════════════════════════════════════════════════════════════════════════════
#  TAB 2 ── INVENTORY DASHBOARD
# ══════════════════════════════════════════════════════════════════════════════
with tab2:
    st.subheader("Live Inventory Dashboard")

    conn = get_conn()
    inv = pd.read_sql_query("""
        SELECT p.product_id, p.barcode, p.name, p.category, p.unit, p.price,
               p.reorder_level, p.supplier,
               COALESCE(SUM(b.quantity),0)  AS total_stock,
               MIN(b.expiry_date)            AS nearest_expiry,
               COUNT(DISTINCT b.batch_id)    AS batches
        FROM products p
        LEFT JOIN batches b ON p.product_id=b.product_id AND b.quantity>0
        GROUP BY p.product_id
        ORDER BY total_stock ASC
    """, conn)
    pending_orders = conn.execute(
        "SELECT COUNT(*) FROM purchase_orders WHERE status='Sent'").fetchone()[0]
    conn.close()

    today = date.today()
    inv["days_left"] = inv["nearest_expiry"].apply(
        lambda x: (date.fromisoformat(x) - today).days if pd.notna(x) else 999)
    inv["stock_status"] = inv.apply(
        lambda r: "Critical" if r["total_stock"] <= r["reorder_level"] * 0.5
        else ("Low" if r["total_stock"] <= r["reorder_level"] else "OK"), axis=1)

    # KPIs
    k1, k2, k3, k4 = st.columns(4)
    k1.metric("Total SKUs",            len(inv))
    k2.metric("Low / Critical Stock",  (inv["stock_status"] != "OK").sum())
    k3.metric("Near Expiry (≤14d)",    (inv["days_left"] <= 14).sum())
    k4.metric("Pending Replenishments", pending_orders)

    st.divider()

    # Stock chart
    color_map = {"OK": "#28a745", "Low": "#ffc107", "Critical": "#dc3545"}
    fig = px.bar(inv.sort_values("total_stock"),
                 x="total_stock", y="name", color="stock_status",
                 color_discrete_map=color_map, orientation="h", height=520,
                 labels={"total_stock": "Units in Stock", "name": ""},
                 title="Stock Level by Product")
    fig.update_layout(legend_title="Status", margin=dict(l=0, r=10, t=40, b=0))
    st.plotly_chart(fig, use_container_width=True)

    # Batch detail
    with st.expander("🔍 View All Batches (Batch-Level Tracking)"):
        conn = get_conn()
        batches_all = pd.read_sql_query("""
            SELECT p.name AS product, p.category, b.batch_code, b.quantity,
                   b.expiry_date, b.received_date
            FROM batches b JOIN products p ON b.product_id=p.product_id
            WHERE b.quantity > 0
            ORDER BY p.name, b.expiry_date ASC
        """, conn)
        conn.close()
        batches_all["days_left"] = batches_all["expiry_date"].apply(
            lambda x: (date.fromisoformat(x) - today).days)
        batches_all["discount"] = batches_all["days_left"].apply(
            lambda d: get_discount(d)[1])
        st.dataframe(batches_all, hide_index=True, use_container_width=True)

    # Receive stock
    st.divider()
    st.markdown("### 📥 Receive New Stock Delivery")
    conn = get_conn()
    pnames = pd.read_sql_query("SELECT product_id, name FROM products ORDER BY name", conn)
    conn.close()

    rc1, rc2, rc3, rc4, rc5 = st.columns([2, 1, 1, 1, 1])
    sel_prod   = rc1.selectbox("Product", pnames["name"].tolist(), key="recv_p")
    recv_qty   = rc2.number_input("Qty Received", min_value=1, value=50, key="recv_q")
    recv_exp   = rc3.date_input("Expiry Date", value=date.today() + timedelta(days=180))
    batch_ref  = rc4.text_input("Batch Ref (optional)", placeholder="AUTO")
    if rc5.button("✅ Record Delivery", type="primary"):
        pid = int(pnames[pnames["name"] == sel_prod]["product_id"].iloc[0])
        bcode = batch_ref.strip() or f"DEL-{datetime.now().strftime('%Y%m%d%H%M%S')}"
        conn = get_conn()
        conn.execute(
            """INSERT INTO batches (product_id,batch_code,quantity,expiry_date,received_date)
               VALUES (?,?,?,?,?)""",
            (pid, bcode, recv_qty, recv_exp.isoformat(), date.today().isoformat()))
        conn.commit()
        conn.close()
        st.success(f"✅ Received {recv_qty} units of **{sel_prod}** — Batch `{bcode}` expires {recv_exp}")
        st.rerun()


# ══════════════════════════════════════════════════════════════════════════════
#  TAB 3 ── ADMIN INTELLIGENCE
# ══════════════════════════════════════════════════════════════════════════════
with tab3:
    st.subheader("Admin Intelligence Panel")

    # ── Slow-moving items ────────────────────────────────────────────────────
    st.markdown("### 🐌 Slow-Moving Items Analyser")
    conn = get_conn()
    slow = pd.read_sql_query("""
        SELECT p.product_id, p.name, p.category, p.price,
               COALESCE(SUM(si.quantity), 0)       AS sold_30d,
               COALESCE(SUM(b.quantity),  0)        AS current_stock
        FROM products p
        LEFT JOIN sale_items si ON p.product_id=si.product_id
                               AND si.sale_date >= date('now','-30 days')
        LEFT JOIN batches b ON p.product_id=b.product_id AND b.quantity>0
        GROUP BY p.product_id
        ORDER BY sold_30d ASC
    """, conn)
    conn.close()

    slow["daily_velocity"] = (slow["sold_30d"] / 30).round(2)
    slow["days_of_stock"]  = slow.apply(
        lambda r: int(r["current_stock"] / r["daily_velocity"])
        if r["daily_velocity"] > 0 else 999, axis=1)
    slow["suggested_discount"] = slow["days_of_stock"].apply(
        lambda d: "35% OFF" if d > 90 else ("20% OFF" if d > 45 else "10% OFF"))
    slow["priority"] = slow["days_of_stock"].apply(
        lambda d: "🔴 Urgent" if d > 90 else ("🟠 Medium" if d > 45 else "🟡 Monitor"))

    cs, ca = st.columns([3, 1], gap="large")
    with cs:
        st.dataframe(
            slow[["name","category","sold_30d","daily_velocity",
                  "current_stock","days_of_stock","suggested_discount","priority"]]
            .rename(columns={
                "name":"Product","category":"Category",
                "sold_30d":"Sold (30d)","daily_velocity":"Daily Avg",
                "current_stock":"Stock","days_of_stock":"Days of Stock",
                "suggested_discount":"Suggested Discount","priority":"Priority"
            }),
            hide_index=True, use_container_width=True)
    with ca:
        st.markdown("**Apply Bulk Discount**")
        disc_pct_bulk = st.slider("Discount %", 5, 50, 20, key="bulk_disc")
        category_filter = st.selectbox("Category", ["All"] + slow["category"].unique().tolist())
        if st.button("Apply Discount", type="primary", use_container_width=True):
            target = slow if category_filter == "All" else slow[slow["category"] == category_filter]
            st.success(f"✅ {disc_pct_bulk}% discount flagged for {len(target)} items"
                       f"{' in ' + category_filter if category_filter != 'All' else ''}!")

    st.divider()

    # ── Demand Forecasting ───────────────────────────────────────────────────
    st.markdown("### 🔮 Demand Forecasting & Smart Replenishment")
    conn = get_conn()
    plist = pd.read_sql_query("SELECT product_id, name FROM products ORDER BY name", conn)
    conn.close()

    fc_col1, fc_col2 = st.columns([2, 1])
    sel_fc = fc_col1.selectbox("Select Product", plist["name"].tolist(), key="fc_prod")
    fc_days = fc_col2.slider("Forecast Horizon (days)", 7, 60, 30)
    pid_fc = int(plist[plist["name"] == sel_fc]["product_id"].iloc[0])

    conn = get_conn()
    hist = pd.read_sql_query("""
        SELECT sale_date, SUM(quantity) AS daily_sales
        FROM sale_items WHERE product_id=?
        GROUP BY sale_date ORDER BY sale_date
    """, conn, params=(pid_fc,))
    curr_stock = conn.execute(
        "SELECT COALESCE(SUM(quantity),0) FROM batches WHERE product_id=? AND quantity>0",
        (pid_fc,)).fetchone()[0]
    conn.close()

    if len(hist) >= 10:
        hist["sale_date"] = pd.to_datetime(hist["sale_date"])
        hist["day_n"] = range(len(hist))

        model = LinearRegression()
        model.fit(hist[["day_n"]], hist["daily_sales"])

        future = pd.DataFrame({
            "day_n":     range(len(hist), len(hist) + fc_days),
            "sale_date": [hist["sale_date"].max() + timedelta(days=i+1) for i in range(fc_days)],
        })
        future["forecast"] = np.clip(model.predict(future[["day_n"]]), 0, None)

        fig2 = go.Figure()
        fig2.add_trace(go.Scatter(
            x=hist["sale_date"], y=hist["daily_sales"],
            name="Historical", line=dict(color="#007bff", width=1.5)))
        fig2.add_trace(go.Scatter(
            x=future["sale_date"], y=future["forecast"],
            name="Forecast", line=dict(color="#28a745", dash="dash", width=2),
            fill="tozeroy", fillcolor="rgba(40,167,69,0.07)"))
        fig2.update_layout(
            title=f"Sales Forecast — {sel_fc} (next {fc_days} days)",
            xaxis_title="Date", yaxis_title="Units / Day",
            height=350, margin=dict(l=0, r=0, t=40, b=0),
            legend=dict(orientation="h", y=1.1))
        st.plotly_chart(fig2, use_container_width=True)

        total_fc    = int(future["forecast"].sum())
        smart_order = max(0, total_fc - int(curr_stock))

        fm1, fm2, fm3 = st.columns(3)
        fm1.metric(f"Forecasted Demand ({fc_days}d)", f"{total_fc} units")
        fm2.metric("Current Stock",                   f"{int(curr_stock)} units")
        fm3.metric("AI-Suggested Order Qty",          f"{smart_order} units",
                   delta="Adjusted by ML model" if smart_order > 0 else "Stock sufficient")
    else:
        st.info("Not enough history yet — complete more sales to unlock forecasting.")


# ══════════════════════════════════════════════════════════════════════════════
#  TAB 4 ── EXPIRY & COMPLIANCE
# ══════════════════════════════════════════════════════════════════════════════
with tab4:
    st.subheader("Expiry Tracking & Food Safety Compliance")

    today = date.today()
    conn = get_conn()
    exp_df = pd.read_sql_query("""
        SELECT p.name, p.category, p.supplier, p.unit, p.price,
               b.batch_code, b.quantity, b.expiry_date, b.received_date
        FROM batches b JOIN products p ON b.product_id=p.product_id
        WHERE b.quantity>0
        ORDER BY b.expiry_date ASC
    """, conn)
    conn.close()

    exp_df["expiry_date"] = pd.to_datetime(exp_df["expiry_date"]).dt.date
    exp_df["days_left"]   = exp_df["expiry_date"].apply(lambda d: (d - today).days)
    exp_df["status"]      = exp_df["days_left"].apply(
        lambda d: "🔴 Expired" if d < 0
        else ("🔴 Critical ≤3d" if d <= 3
        else ("🟠 Warning ≤7d"  if d <= 7
        else ("🟡 Near Expiry ≤30d" if d <= 30 else "🟢 Good"))))
    exp_df["auto_discount"] = exp_df["days_left"].apply(lambda d: get_discount(d)[1])
    exp_df["stock_value"]   = exp_df["quantity"] * exp_df["price"]

    # KPIs
    e1, e2, e3, e4 = st.columns(4)
    e1.metric("Expired Items",         (exp_df["days_left"] < 0).sum())
    e2.metric("Critical (≤3d)",        exp_df["days_left"].between(0, 3).sum())
    e3.metric("Warning (≤7d)",         exp_df["days_left"].between(4, 7).sum())
    e4.metric("At Risk Stock Value",
              money(exp_df[exp_df['days_left']<=30]['stock_value'].sum()))

    st.divider()

    # Heatmap by category
    heat = exp_df[exp_df["days_left"] <= 30].copy()
    if not heat.empty:
        heat_agg = heat.groupby("category")["stock_value"].sum().reset_index()
        fig3 = px.bar(heat_agg, x="category", y="stock_value",
                      title="At-Risk Stock Value by Category (≤30 days to expiry)",
                      labels={"stock_value": f"{STORE_CURRENCY_CODE} Value", "category": "Category"},
                      color="stock_value", color_continuous_scale="RdYlGn_r",
                      height=300)
        fig3.update_layout(margin=dict(l=0, r=0, t=40, b=0), coloraxis_showscale=False)
        st.plotly_chart(fig3, use_container_width=True)

    # Filter & table
    status_opts = exp_df["status"].unique().tolist()
    default_sel = [s for s in status_opts if "🔴" in s or "🟠" in s]
    sel_status  = st.multiselect("Filter by Status", status_opts, default=default_sel)
    filtered    = exp_df[exp_df["status"].isin(sel_status)] if sel_status else exp_df

    st.dataframe(
        filtered[["name","category","batch_code","quantity","unit",
                  "expiry_date","days_left","status","auto_discount","supplier"]]
        .rename(columns={
            "name":"Product","category":"Category","batch_code":"Batch ID",
            "quantity":"Qty","unit":"Unit","expiry_date":"Expiry Date",
            "days_left":"Days Left","status":"Status",
            "auto_discount":"Auto Discount","supplier":"Supplier"
        }),
        hide_index=True, use_container_width=True)

    # Daily food safety report
    st.divider()
    st.markdown("### 📋 Daily Food Safety Report")
    st.caption(f"Generated: {today.strftime('%A, %d %B %Y')} — For shelf inspection by floor staff")

    report = exp_df[exp_df["days_left"] <= 30].sort_values("days_left")
    if report.empty:
        st.success("✅ All products have >30 days remaining. No shelf action required today.")
    else:
        for _, row in report.iterrows():
            if row["days_left"] < 0:
                action = "**🚨 REMOVE FROM SHELF IMMEDIATELY — Product expired**"
            elif row["days_left"] <= 3:
                action = "🔴 Apply discount sticker & move to front — Critical"
            elif row["days_left"] <= 7:
                action = "🟠 Apply discount label — check daily"
            else:
                action = "🟡 Move to front of shelf (FEFO) — monitor"

            st.markdown(
                f"- **{row['name']}** &nbsp;|&nbsp; Batch `{row['batch_code']}` &nbsp;|&nbsp; "
                f"{row['days_left']}d left &nbsp;|&nbsp; {row['quantity']} {row['unit']} &nbsp;|&nbsp; "
                f"{row['auto_discount']} &nbsp;|&nbsp; {action}")


# ══════════════════════════════════════════════════════════════════════════════
#  TAB 5 ── REPORTS & ANALYTICS
# ══════════════════════════════════════════════════════════════════════════════
with tab5:
    st.subheader("Reports & Analytics")

    conn = get_conn()

    rev = pd.read_sql_query("""
        SELECT COALESCE(SUM(final_price),0)          AS net_revenue,
               COALESCE(SUM(unit_price*quantity),0)  AS gross_revenue,
               COALESCE(COUNT(DISTINCT txn_id),0)    AS transactions,
               COALESCE(SUM(quantity),0)             AS units_sold
        FROM sale_items
    """, conn).iloc[0]

    disc_saved = pd.read_sql_query("""
        SELECT COALESCE(SUM((unit_price - final_price/quantity)*quantity),0) AS saved
        FROM sale_items WHERE discount_pct>0
    """, conn).iloc[0]["saved"]

    orders_count = conn.execute(
        "SELECT COUNT(*) FROM purchase_orders WHERE status='Sent'").fetchone()[0]

    # Stockout loss avoided: each auto-replenishment order prevented ~1 day of avg sales loss
    avg_daily_rev = float(rev["net_revenue"]) / max(
        conn.execute("SELECT COUNT(DISTINCT sale_date) FROM sale_items").fetchone()[0], 1)
    stockout_avoided = round(orders_count * avg_daily_rev * 0.5, 2)

    conn.close()

    # ── Intelligence value panel ─────────────────────────────────────────────
    st.markdown("### 💡 Intelligent System Value")
    with st.container(border=True):
        iv1, iv2, iv3, iv4 = st.columns(4)
        iv1.metric("Revenue Saved via Discounting",
                   money(disc_saved),
                   help="Near-expiry products sold instead of being wasted")
        iv2.metric("Stockout Losses Prevented",
                   money(stockout_avoided),
                   help="Estimated revenue protected by auto-replenishment")
        iv3.metric("Total System Intelligence Value",
                   money(disc_saved + stockout_avoided))
        iv4.metric("Auto Purchase Orders Fired", orders_count)

    st.divider()

    # ── Waste vs Profit chart ────────────────────────────────────────────────
    st.markdown("### 📊 Waste vs Profit — Financial Health")
    conn = get_conn()
    monthly = pd.read_sql_query("""
        SELECT strftime('%Y-%m', sale_date) AS month,
               SUM(final_price)                AS net_revenue,
               SUM((unit_price - final_price/NULLIF(quantity,0))*quantity) AS discounts_given
        FROM sale_items
        GROUP BY month ORDER BY month
    """, conn)
    conn.close()

    if not monthly.empty:
        monthly["waste_prevented_est"] = monthly["discounts_given"] * 2.5
        fig4 = go.Figure()
        fig4.add_trace(go.Bar(name="Net Revenue",       x=monthly["month"],
                               y=monthly["net_revenue"],  marker_color="#007bff"))
        fig4.add_trace(go.Bar(name="Discounts Given",   x=monthly["month"],
                               y=monthly["discounts_given"], marker_color="#ffc107"))
        fig4.add_trace(go.Scatter(name="Waste Prevented (est.)", x=monthly["month"],
                                   y=monthly["waste_prevented_est"],
                                   line=dict(color="#28a745", width=2, dash="dot"),
                                   mode="lines+markers"))
        fig4.update_layout(barmode="group", title="Monthly Revenue, Discounts & Waste Prevention",
                           height=360, margin=dict(l=0, r=0, t=40, b=0),
                           legend=dict(orientation="h", y=1.12))
        st.plotly_chart(fig4, use_container_width=True)

    # ── Revenue trend & top products ─────────────────────────────────────────
    conn = get_conn()
    daily_rev = pd.read_sql_query("""
        SELECT sale_date, SUM(final_price) AS revenue
        FROM sale_items GROUP BY sale_date ORDER BY sale_date
    """, conn)
    top5 = pd.read_sql_query("""
        SELECT p.name, SUM(si.final_price) AS revenue
        FROM sale_items si JOIN products p ON si.product_id=p.product_id
        GROUP BY p.product_id ORDER BY revenue DESC LIMIT 5
    """, conn)
    cat_rev = pd.read_sql_query("""
        SELECT p.category, SUM(si.final_price) AS revenue
        FROM sale_items si JOIN products p ON si.product_id=p.product_id
        GROUP BY p.category ORDER BY revenue DESC
    """, conn)
    orders_log = pd.read_sql_query("""
        SELECT po.order_id, p.name, po.quantity, po.supplier, po.status, po.created_at
        FROM purchase_orders po JOIN products p ON po.product_id=p.product_id
        ORDER BY po.created_at DESC LIMIT 25
    """, conn)
    conn.close()

    if not daily_rev.empty:
        st.markdown("### 📈 Daily Revenue Trend")
        fig5 = px.area(daily_rev, x="sale_date", y="revenue",
                       labels={"revenue":f"Revenue ({STORE_CURRENCY_CODE})","sale_date":"Date"},
                       color_discrete_sequence=["#007bff"], height=280)
        fig5.update_layout(margin=dict(l=0, r=0, t=10, b=0))
        st.plotly_chart(fig5, use_container_width=True)

    ct1, ct2 = st.columns(2)
    with ct1:
        st.markdown("**Top 5 Products by Revenue**")
        fig6 = px.bar(top5, x="revenue", y="name", orientation="h",
                      labels={"revenue":STORE_CURRENCY_CODE,"name":""},
                      color_discrete_sequence=["#28a745"], height=260)
        fig6.update_layout(margin=dict(l=0, r=0, t=10, b=0))
        st.plotly_chart(fig6, use_container_width=True)
    with ct2:
        st.markdown("**Sales by Category**")
        fig7 = px.pie(cat_rev, names="category", values="revenue", hole=0.45, height=260)
        fig7.update_layout(margin=dict(l=0, r=0, t=10, b=0))
        st.plotly_chart(fig7, use_container_width=True)

    # ── Purchase orders log ───────────────────────────────────────────────────
    st.divider()
    st.markdown("**📦 Auto-Replenishment Order Log**")
    if not orders_log.empty:
        st.dataframe(orders_log.rename(columns={
            "order_id":"Order #","name":"Product","quantity":"Qty",
            "supplier":"Supplier","status":"Status","created_at":"Triggered At"
        }), hide_index=True, use_container_width=True)
    else:
        st.info("No orders yet — complete some sales to trigger auto-replenishment.")
