# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T14:22:27.302130+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0825` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0691` n `13`; crypto_alt avg `-0.0299` n `239`; crypto_major avg `0.1561` n `8`; equity avg `0.1573` n `168`; fx avg `-0.0145` n `6`; index avg `0.0077` n `27`; metal avg `-0.0477` n `21`; unknown avg `0.986` n `1265`
- 1h: commodity avg `-0.0135` n `13`; crypto_alt avg `-0.8439` n `239`; crypto_major avg `-0.8734` n `8`; equity avg `-0.4755` n `168`; fx avg `-0.0571` n `6`; index avg `-0.0262` n `27`; metal avg `-0.2112` n `21`; unknown avg `5.5276` n `1259`
- 4h: commodity avg `-0.1093` n `13`; crypto_alt avg `-0.97` n `239`; crypto_major avg `-1.1249` n `8`; equity avg `-0.7214` n `168`; fx avg `-0.091` n `6`; index avg `-0.0424` n `27`; metal avg `-0.3545` n `21`; unknown avg `93.9833` n `1205`
- 24h: commodity avg `0.1228` n `13`; crypto_alt avg `-0.4173` n `239`; crypto_major avg `-0.3406` n `8`; equity avg `0.5957` n `168`; fx avg `-0.2345` n `6`; index avg `0.174` n `27`; metal avg `-0.4355` n `20`; unknown avg `12.5445` n `1025`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1334`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.122`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1197`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0976`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0935`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0888`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0851`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0849`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0726`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0674`, n `668`, weak_sample_signal
