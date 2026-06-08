# KOROK BOT

"""
CAGOBOT - Integrated Waste Management & Recycling Prototype
Combines modules: segregation, forecasting, smart recycler, logistics optimizer (simple),
monitoring, education/incentives simulation, and a small CLI dashboard.

Run with:
    python CAGOBOT.py

This is a local simulation/prototype intended to demonstrate architecture. Replace simulated
sensors and heuristics with real models and data when available.
"""
import time
import random
import threading
from typing import Dict, Any, List
from datetime import datetime, timedelta
import sys
from pathlib import Path


# Ensure package directory is on sys.path so imports work even if folder name or editor
# indexing confuses static analysis. This makes the script runnable from other CWDs.
_ROOT = Path(__file__).resolve().parent
if str(_ROOT) not in sys.path:
    sys.path.insert(0, str(_ROOT))
from dataclasses import dataclass, field


# --- Inlined minimal event bus ---
class EventBus:
    def __init__(self):
        # topic -> list of callables
        self._subscribers = {}

    def subscribe(self, topic: str, callback):
        self._subscribers.setdefault(topic, []).append(callback)

    def publish(self, topic: str, event: dict):
        for cb in list(self._subscribers.get(topic, [])):
            try:
                cb(event)
            except Exception:
                # keep bus resilient in prototype
                pass


# --- Inlined models ---
@dataclass
class WasteItem:
    id: str
    weight_kg: float = 0.0
    material: str = 'unknown'
    image_tags: list = field(default_factory=list)


@dataclass
class Bin:
    id: str
    capacity_kg: float
    accepted_materials: list = field(default_factory=list)
    current_kg: float = 0.0

    def fill_ratio(self) -> float:
        try:
            return min(1.0, self.current_kg / float(self.capacity_kg))
        except Exception:
            return 0.0


@dataclass
class CommunitySnapshot:
    timestamp: float
    bins: dict
    recent_items: list


# --- Inlined simple segregation heuristics ---
def classify_waste(sensor: dict) -> dict:
    """Heuristic classifier: uses material_hint and image_tags to decide material and bin."""
    hint = (sensor.get('material_hint') or '').lower()
    tags = [t.lower() for t in (sensor.get('image_tags') or [])]
    chem = sensor.get('chemical_sensor', 0.0)

    mapping = {
        'plastic': 'plastic',
        'glass': 'glass',
        'metal': 'metal',
        'organic': 'organic',
        'hazardous': 'hazardous',
        'paper': 'paper'
    }

    if hint in mapping:
        mat = mapping[hint]
        return {'material': mat, 'bin': mat}

    # infer from tags
    for k in mapping.keys():
        if k in tags:
            return {'material': mapping[k], 'bin': mapping[k]}

    # chemical sensor heuristic for hazardous
    if chem and chem > 0.5:
        return {'material': 'hazardous', 'bin': 'hazardous'}

    # default to general
    return {'material': 'mixed', 'bin': 'general'}


def attempt_secondary_segregation(item_repr: dict) -> dict:
    """Try to split mixed/general by image tags."""
    tags = [t.lower() for t in (item_repr.get('image_tags') or [])]
    if 'bottle' in tags or 'plastic' in tags:
        return {'material': 'plastic', 'bin': 'plastic'}
    if 'can' in tags or 'tin' in tags or 'metal' in tags:
        return {'material': 'metal', 'bin': 'metal'}
    if 'leaf' in tags or 'food' in tags or 'organic' in tags:
        return {'material': 'organic', 'bin': 'organic'}
    if 'glass' in tags:
        return {'material': 'glass', 'bin': 'glass'}
    if 'paper' in tags or 'cardboard' in tags:
        return {'material': 'paper', 'bin': 'paper'}
    return {'material': 'mixed', 'bin': 'general'}


# --- Inlined forecasting ---
def moving_average_forecast(history: list, periods: int = 7) -> list:
    # Backwards-compatible simple moving average (kept for reference).
    if not history:
        return [0.0] * periods
    window = min(len(history), periods)
    avg = sum(history[-window:]) / float(window) if window > 0 else 0.0
    return [round(avg, 4)] * periods


def moving_average_forecast_with_ci(history: list, periods: int = 7) -> list:
    """Return a list of dicts with predicted_kg and a simple confidence interval.

    Uses sample mean and standard deviation to produce a normal-approx CI:
      ci = mean +/- z * (std / sqrt(n))
    If there is insufficient data (n < 2) the CI will collapse to the mean.
    """
    import statistics

    if not history:
        return [{'predicted_kg': 0.0, 'ci_lower': 0.0, 'ci_upper': 0.0} for _ in range(periods)]

    n = len(history)
    mean = sum(history) / float(n)
    try:
        # population stdev is okay for prototype; if n==1 stdev=0
        stdev = statistics.pstdev(history) if n > 1 else 0.0
    except Exception:
        stdev = 0.0

    se = stdev / (n ** 0.5) if n > 0 else 0.0
    z = 1.96  # ~95% CI
    lower = max(0.0, mean - z * se)
    upper = max(0.0, mean + z * se)

    predicted = round(mean, 4)
    lower = round(lower, 4)
    upper = round(upper, 4)

    return [{'predicted_kg': predicted, 'ci_lower': lower, 'ci_upper': upper} for _ in range(periods)]


# --- Inlined SmartRecycler ---
class SmartRecycler:
    def __init__(self):
        self.processed_counts = {}
        self.energy_kwh = 0.0

    def process_item(self, item: dict) -> dict:
        mat = item.get('material', 'unknown')
        w = float(item.get('weight_kg', 0.0))
        # simple simulated processing: energy cost per kg
        energy = round(0.03 * w, 4)
        self.energy_kwh += energy
        self.processed_counts[mat] = self.processed_counts.get(mat, 0) + 1

        action = 'sorted_to_recycling' if mat in ('plastic', 'paper', 'metal', 'glass') else 'stored' if mat == 'organic' else 'isolated' if mat == 'hazardous' else 'handed_to_general'
        return {'material': mat, 'weight_kg': w, 'action': action, 'energy_used_kwh': energy}

    def status(self):
        return {'processed_counts': dict(self.processed_counts), 'energy_kwh': round(self.energy_kwh, 4)}


# Simple in-memory state
class CAGOBOTOrchestrator:
    def __init__(self):
        self.bus = EventBus()
        self.bins: Dict[str, Bin] = {
            'bin_plastic': Bin(id='bin_plastic', capacity_kg=100, accepted_materials=['plastic']),
            'bin_glass': Bin(id='bin_glass', capacity_kg=100, accepted_materials=['glass']),
            'bin_metal': Bin(id='bin_metal', capacity_kg=100, accepted_materials=['metal']),
            'bin_organic': Bin(id='bin_organic', capacity_kg=200, accepted_materials=['organic']),
            'bin_hazardous': Bin(id='bin_hazardous', capacity_kg=50, accepted_materials=['hazardous']),
            'bin_general': Bin(id='bin_general', capacity_kg=300, accepted_materials=['mixed','paper'])
        }
        # Per-bin history (list of recorded weights for that bin) used for per-bin forecasts
        self.history_by_bin: Dict[str, List[float]] = {k: [] for k in self.bins.keys()}
        self.recycler = SmartRecycler()
        self.recent_items: List[WasteItem] = []
        self.history_totals: List[float] = []
        self.lock = threading.Lock()

        # Subscribe to simulated sensor topic
        self.bus.subscribe('sensor.waste', self._on_waste_sensor)

    def _on_waste_sensor(self, event: Dict[str, Any]):
        payload = event.get('payload', {})
        # build WasteItem
        item = WasteItem(
            id=str(random.randint(1000,9999)),
            weight_kg=payload.get('weight_kg', 0.1),
            material=payload.get('material_hint','unknown'),
            image_tags=payload.get('image_tags', []),
        )

        classified = classify_waste({'material_hint': item.material, 'image_tags': item.image_tags, 'chemical_sensor': payload.get('chemical_sensor',0.0)})
        if classified.get('bin') == 'general':
            classified = attempt_secondary_segregation({'image_tags': item.image_tags})

        item.material = classified.get('material', item.material)
        with self.lock:
            self.recent_items.append(item)
            # update appropriate bin
            target_bin_key = 'bin_general'
            if classified.get('bin'):
                bin_key = 'bin_' + classified.get('bin')
                if bin_key in self.bins:
                    target_bin_key = bin_key
            b = self.bins[target_bin_key]
            b.current_kg += item.weight_kg
            # record overall and per-bin history for forecasting
            self.history_totals.append(item.weight_kg)
            try:
                self.history_by_bin[b.id].append(item.weight_kg)
            except Exception:
                # if bin id not in history map for some reason, ignore; prototype tolerant
                pass

            # If bin nearly full, emit alert
            if b.fill_ratio() > 0.9:
                self.bus.publish('alert.bin_full', {'bin_id': b.id, 'fill_ratio': b.fill_ratio()})

            # send to smart recycler if recyclable
            if item.material in ('plastic','paper','metal','glass'):
                res = self.recycler.process_item({'material': item.material, 'weight_kg': item.weight_kg})
                print('[Recycler] processed:', res)

    def simulate_waste_generation(self, iterations: int = 10, delay: float = 0.5):
        for _ in range(iterations):
            payload = {
                'weight_kg': round(random.uniform(0.05, 5.0), 2),
                'material_hint': random.choice(['plastic','glass','metal','organic','hazardous','paper','plastic']),
                'image_tags': random.choice([['bottle','plastic'], ['leaf','organic'], ['can','metal'], ['bag','plastic'], ['vial','hazardous']]),
                'chemical_sensor': random.random()*0.6
            }
            self.bus.publish('sensor.waste', {'payload': payload})
            time.sleep(delay)

    def forecast_waste(self):
        # Provide both overall forecast and per-bin forecasts with simple CI
        overall = moving_average_forecast_with_ci(self.history_totals, periods=7)

        per_bin = {}
        for bin_id, hist in self.history_by_bin.items():
            per_bin[bin_id] = moving_average_forecast_with_ci(hist, periods=7)

        return {
            'overall': overall,
            'per_bin': per_bin
        }

    def get_status(self) -> Dict[str, Any]:
        with self.lock:
            bins_status = {k: {'current_kg': v.current_kg, 'capacity_kg': v.capacity_kg, 'fill_ratio': v.fill_ratio()} for k,v in self.bins.items()}
            recycler_status = self.recycler.status()
            forecast = self.forecast_waste()
            recent = [ {'id': it.id, 'mat': it.material, 'w': it.weight_kg} for it in self.recent_items[-10:] ]
        return {
            'bins': bins_status,
            'recycler': recycler_status,
            'forecast_next_7_days': forecast,
            'recent_items': recent
        }

    def optimize_collection_routes(self):
        # Saringan tong yang perlu dilawat (>50% penuh)
        to_visit = [b for b in self.bins.values() if b.fill_ratio() > 0.5]
        
        # Kira masa pemprosesan untuk setiap tong
        def calc_processing_time(bin):
            base_time = 15  # Masa asas 15 minit per tong
            
            # Tambah masa berdasarkan berat
            weight_factor = bin.current_kg / 20  # Setiap 20kg tambah masa
            
            # Tambah masa untuk sisa khas
            type_factor = 1.0
            if 'hazardous' in bin.accepted_materials:
                type_factor = 2.0  # Sisa berbahaya x2 masa
            elif 'organic' in bin.accepted_materials:
                type_factor = 1.5  # Sisa organik x1.5 masa
            
            total_time = (base_time + weight_factor) * type_factor
            return round(total_time)

        # Susun tong berdasarkan keutamaan (fill ratio) dan kira jumlah masa
        to_visit.sort(key=lambda x: x.fill_ratio(), reverse=True)
        route = [b.id for b in to_visit]
        processing_times_min = {b.id: calc_processing_time(b) for b in to_visit}
        
        # Tukar masa dari minit ke jam untuk setiap tong
        processing_times_hour = {bin_id: round(minutes/60, 2) for bin_id, minutes in processing_times_min.items()}
        total_time_hour = round(sum(processing_times_min.values()) / 60, 2)
        
        return {
            'route': route,
            'processing_times_hour': processing_times_hour,
            'total_time_hour': total_time_hour
        }

    def recommend_item_placement(self, item_description: Dict[str, Any]) -> Dict[str, Any]:
        """Given an item description (material_hint, image_tags, weight),
        recommend which bin to place it in and provide short user advice.
        """
        classified = classify_waste(item_description)
        # attempt secondary segregation for mixed/general
        if classified.get('bin') == 'general':
            classified = attempt_secondary_segregation(item_description)

        bin_key = 'bin_general'
        if classified.get('bin'):
            candidate = 'bin_' + classified.get('bin')
            if candidate in self.bins:
                bin_key = candidate

        # Basic advice per material
        material = classified.get('material', 'unknown')
        advice = []
        
        # Nasihat umum untuk semua jenis sisa
        general_advice = [
            'Asingkan mengikut jenis bahan untuk memudahkan kitar semula.',
            'Pastikan sisa dalam keadaan bersih dan kering.',
            'Jangan campurkan sisa berbahaya dengan sisa biasa.'
        ]
        
        # Nasihat khusus mengikut jenis bahan
        if material == 'plastic':
            advice = [
                'Kosongkan dan bilas bekas plastik sebelum buang',
                'Tanggalkan penutup dan label jika boleh',
                'Kepal atau tekan untuk jimatkan ruang',
                'Pastikan plastik bersih dari sisa makanan'
            ]
        elif material == 'glass':
            advice = [
                'Balut kaca pecah dengan kertas untuk keselamatan',
                'Asingkan kaca mengikut warna jika boleh',
                'Bilas bekas kaca dari sisa cecair',
                'Tanggalkan penutup logam sebelum buang'
            ]
        elif material == 'metal':
            advice = [
                'Kosongkan dan bilas tin dari sisa makanan',
                'Tekan tin untuk jimatkan ruang',
                'Asingkan tin aluminium dan tin besi',
                'Pastikan tiada bahan berbahaya dalam bekas logam'
            ]
        elif material == 'organic':
            advice = [
                'Gunakan beg kompos khas jika ada',
                'Asingkan sisa basah dari sisa kering',
                'Elakkan bahan yang lambat terurai',
                'Potong sisa kepada saiz lebih kecil untuk pengkomposan lebih cepat'
            ]
        elif material == 'hazardous':
            advice = [
                'Pakai sarung tangan ketika mengendalikan sisa berbahaya',
                'Simpan dalam bekas asal atau bekas selamat',
                'Jangan campurkan dengan sisa biasa',
                'Hantar ke pusat pelupusan sisa berbahaya yang sah'
            ]
        elif material == 'paper':
            advice = [
                'Lipat kotak dan kertas untuk jimatkan ruang',
                'Pastikan kertas tidak basah atau kotor',
                'Asingkan kertas mengikut jenis (suratkhabar, majalah, kardboard)',
                'Buang klip kertas dan bahan logam'
            ]
        else:
            advice = [
                'Periksa label kitar semula pada item',
                'Rujuk panduan kitar semula tempatan',
                'Jika ragu, letakkan dalam tong sampah biasa',
                'Elakkan mencampur dengan bahan berbahaya'
            ]
        
        # Tambah nasihat umum
        advice.extend(general_advice)

        # Additional note about bin fill
        b = self.bins.get(bin_key)
        fill_note = None
        if b and b.fill_ratio() > 0.9:
            fill_note = f"Nota: Tong {b.id} hampir penuh ({b.fill_ratio()*100:.0f}%). Pertimbangkan tong lain atau tunggu kutipan."

        return {
            'recommended_bin': bin_key,
            'material': material,
            'advice': advice,
            'bin_fill_note': fill_note
        }

# Small CLI
def run_cli():
    orch = CAGOBOTOrchestrator()
    print('CAGOBOT Waste Management Prototype')

    def prompt_choice(options: list, prompt_text: str, allow_multi: bool = False):
        """Show numbered options and return the selected option (or list) or None.
        - options: list of display strings
        - if allow_multi is True, user may input comma-separated numbers
        Returns either a single option string, a list of option strings, or None.
        """
        if not options:
            return None
        for i, opt in enumerate(options, start=1):
            print(f"  {i}. {opt}")
        sel = input(prompt_text).strip()
        if not sel:
            return None
        try:
            if allow_multi:
                picks = [int(s) for s in sel.split(',') if s.strip().isdigit()]
                return [options[p-1] for p in picks if 1 <= p <= len(options)]
            else:
                p = int(sel)
                return options[p-1] if 1 <= p <= len(options) else None
        except Exception:
            return None

    while True:
        print('\nCommands: simulate, status, forecast, optimize, quit')
        cmd = input('> ').strip().lower()
        if cmd == 'simulate':
            n = input('How many items to simulate? (default 10) > ').strip()
            try:
                n = int(n) if n else 10
            except ValueError:
                n = 10
            t = input('Delay between items (seconds, default 0.3) > ').strip()
            try:
                t = float(t) if t else 0.3
            except ValueError:
                t = 0.3
            print('Simulating...')
            orch.simulate_waste_generation(iterations=n, delay=t)
            print('Done')
        elif cmd == 'status':
            st = orch.get_status()
            print('\n--- STATUS ---')
            print('Bins:')
            for k,v in st['bins'].items():
                print(f"{k}: {v['current_kg']:.2f}/{v['capacity_kg']} kg (fill {v['fill_ratio']*100:.1f}%)")
            print('\nRecycler:')
            print(st['recycler'])
            print('\nRecent items:')
            for it in st['recent_items']:
                print(it)
        elif cmd == 'forecast':
            res = orch.forecast_waste()
            overall = res.get('overall', [])
            per_bin = res.get('per_bin', {})

            print('\nOverall forecast (next 7 days):')
            for i, v in enumerate(overall):
                date = (datetime.now() + timedelta(days=i)).strftime('%Y-%m-%d')
                print(f"{date}: {v['predicted_kg']:.2f} kg (CI {v['ci_lower']:.2f}-{v['ci_upper']:.2f})")

            print('\nPer-bin forecasts:')
            for bin_id, forecasts in per_bin.items():
                print(f"\n{bin_id}:")
                for i, v in enumerate(forecasts):
                    date = (datetime.now() + timedelta(days=i)).strftime('%Y-%m-%d')
                    print(f"  {date}: {v['predicted_kg']:.2f} kg (CI {v['ci_lower']:.2f}-{v['ci_upper']:.2f})")
        elif cmd == 'optimize':
            r = orch.optimize_collection_routes()
            print('\nOptimized route:')
            print(r)
        elif cmd == 'recommend':
            print('\nRecommend placement for an item to recycle')
            # Offer material choices
            materials = ['plastic', 'glass', 'metal', 'organic', 'hazardous', 'paper', 'unknown']
            print('\nChoose material hint or press Enter to skip:')
            mat_choice = prompt_choice(materials, 'Select number > ')
            material = mat_choice if isinstance(mat_choice, str) else ''

            # Offer common tag choices
            common_tags = ['bottle', 'can', 'leaf', 'bag', 'vial', 'cardboard']
            print('\nChoose image tags (you can enter comma-separated numbers), or press Enter to skip:')
            tag_selection = prompt_choice(common_tags, 'Select numbers (e.g. 1,3) > ', allow_multi=True)
            if tag_selection:
                tag_list = tag_selection
            else:
                tags = input('Or type custom tags (comma-separated) > ').strip()
                tag_list = [t.strip().lower() for t in tags.split(',')] if tags else []

            weight = input('Approx weight in kg (e.g., 0.2) > ').strip()
            try:
                weight_f = float(weight) if weight else 0.1
            except ValueError:
                weight_f = 0.1

            item_desc = {'material_hint': material, 'image_tags': tag_list, 'weight_kg': weight_f, 'chemical_sensor': 0.0}
            rec = orch.recommend_item_placement(item_desc)
            print('\nRecommendation:')
            print(f"- Material classified: {rec['material']}")
            print(f"- Recommended bin: {rec['recommended_bin']}")
            if rec.get('bin_fill_note'):
                print(f"- {rec['bin_fill_note']}")
            print('\nAdvice (choose one to acknowledge):')
            user_choice = prompt_choice(rec.get('advice', []), 'Select number to choose > ')
            if user_choice:
                print(f"You selected: {user_choice}")

            # Show all bins to allow user to override recommended bin
            print('\nAvailable bins (choose one to override or press Enter to accept recommendation):')
            bin_list = [f"{k} (fill {v.current_kg}/{v.capacity_kg} kg)" for k, v in orch.bins.items()]
            bsel = prompt_choice(bin_list, 'Select number > ')
            if bsel:
                # find bin key from selection string
                sel_key = bsel.split()[0]
                print(f"Final bin selected: {sel_key}")
            else:
                sel_key = rec['recommended_bin']
                print(f"Final bin selected: {sel_key}")

            # Ask whether to submit this item to the system
            submit = input('\nSubmit this item to the processing pipeline? (y/N) > ').strip().lower()
            if submit == 'y':
                payload = {'weight_kg': weight_f, 'material_hint': material, 'image_tags': tag_list, 'chemical_sensor': 0.0}
                orch.bus.publish('sensor.waste', {'payload': payload})
                time.sleep(0.1)

                # If user overrode bin, move the recorded weight from auto bin to chosen bin
                auto_bin = rec.get('recommended_bin')
                with orch.lock:
                    # adjust bins if override and different
                    if sel_key and auto_bin and sel_key != auto_bin and sel_key in orch.bins and auto_bin in orch.bins:
                        # try to revert from auto_bin and add to sel_key
                        move_w = payload.get('weight_kg', 0.0)
                        orch.bins[auto_bin].current_kg = max(0.0, orch.bins[auto_bin].current_kg - move_w)
                        orch.bins[sel_key].current_kg += move_w

                # Show immediate processing summary
                print('\nSubmitted. Processing summary:')
                print(f"- material: {material or rec.get('material')}, weight: {weight_f} kg")
                with orch.lock:
                    if orch.recent_items:
                        last = orch.recent_items[-1]
                        print(f"- processed id: {last.id}, classified: {last.material}")
                print('\nRecycler status:')
                print(orch.recycler.status())
                b = orch.bins.get(sel_key)
                if b:
                    print(f"\nBin {b.id}: {b.current_kg:.2f}/{b.capacity_kg} kg (fill {b.fill_ratio()*100:.1f}%)")
            else:
                print(f"Final bin selected: {rec['recommended_bin']}")
        elif cmd == 'add':
            print('\nAdd a waste item into the system (will be processed).')
            # Choose material from list
            materials = ['plastic', 'glass', 'metal', 'organic', 'hazardous', 'paper']
            print('\nChoose material hint (or press Enter to cancel):')
            mat = prompt_choice(materials, 'Select number > ')
            if not mat:
                print('Cancelled.')
                continue
            material = mat

            # Choose tags from common list or enter custom
            common_tags = ['bottle', 'can', 'leaf', 'bag', 'vial', 'cardboard']
            print('\nChoose image tags (you can enter comma-separated numbers), or press Enter to type custom tags:')
            tag_selection = prompt_choice(common_tags, 'Select numbers (e.g. 1,3) > ', allow_multi=True)
            if tag_selection:
                tag_list = tag_selection
            else:
                tags = input('Type custom tags (comma-separated) > ').strip()
                tag_list = [t.strip().lower() for t in tags.split(',')] if tags else []

            weight = input('Weight in kg (e.g., 0.25) > ').strip()
            chem = input('Chemical sensor reading (0.0-1.0, optional, default 0.0) > ').strip()
            try:
                weight_f = float(weight) if weight else round(random.uniform(0.05, 1.0), 2)
            except ValueError:
                weight_f = 0.1
            try:
                chem_f = float(chem) if chem else 0.0
            except ValueError:
                chem_f = 0.0
            payload = {
                'weight_kg': weight_f,
                'material_hint': material,
                'image_tags': tag_list,
                'chemical_sensor': chem_f
            }
            orch.bus.publish('sensor.waste', {'payload': payload})
            # small pause to allow processing (handlers run synchronously but give tiny slack)
            time.sleep(0.1)

            # Provide immediate feedback to the user: classification, recommended bin, advice,
            # processed item summary and recycler/bin status.
            try:
                rec = orch.recommend_item_placement({'material_hint': payload.get('material_hint'), 'image_tags': payload.get('image_tags', []), 'weight_kg': payload.get('weight_kg', 0.0), 'chemical_sensor': payload.get('chemical_sensor', 0.0)})
                print('\nItem submitted and processed:')
                print(f"- Material classified: {rec.get('material')}")
                print(f"- Recommended bin: {rec.get('recommended_bin')}")
                if rec.get('bin_fill_note'):
                    print(f"- {rec.get('bin_fill_note')}")

                # Present advice as choices
                print('\nAdvice (choose one to acknowledge):')
                chosen = prompt_choice(rec.get('advice', []), 'Select number to choose > ')
                if chosen:
                    print(f"You selected advice: {chosen}")

                # Show the last processed item if available
                with orch.lock:
                    if orch.recent_items:
                        last = orch.recent_items[-1]
                        print('\nProcessed item record:')
                        print(f"- id: {last.id}, material: {last.material}, weight: {last.weight_kg} kg")
                    else:
                        print('\nNote: item not found in recent records (processing may be delayed).')

                # Show updated recycler status and allow bin override
                print('\nRecycler status:')
                print(orch.recycler.status())
                print('\nAvailable bins (choose one to override recommended bin)')
                bin_list = [f"{k} (fill {v.current_kg}/{v.capacity_kg} kg)" for k, v in orch.bins.items()]
                bsel = prompt_choice(bin_list, 'Select number to place item in (press Enter to keep recommendation) > ')
                if bsel:
                    sel_key = bsel.split()[0]
                    # emulate placing in chosen bin by updating bin totals
                    with orch.lock:
                        chosen_bin = orch.bins.get(sel_key)
                        if chosen_bin:
                            chosen_bin.current_kg += payload.get('weight_kg', 0.0)
                    print(f"Item recorded in {sel_key}")
                else:
                    print(f"Item recorded in recommended bin: {rec.get('recommended_bin')}")
                    # ensure recorded (already updated by bus handler)
            except Exception as e:
                print('Item submitted for processing. (failed to produce detailed output)')
                # swallow details in prototype
        elif cmd == 'quit' or cmd == 'exit':
            print('Bye')
            break
        else:
            print('Unknown command')

if __name__ == '__main__':
    run_cli()

