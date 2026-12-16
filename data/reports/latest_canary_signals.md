# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T16:07:27.258118+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.6921` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.388` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.2106` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-1.7463` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0796` n `13`; crypto_alt avg `-0.4203` n `240`; crypto_major avg `-0.2088` n `8`; equity avg `-0.5719` n `169`; fx avg `-0.0019` n `6`; index avg `-0.0448` n `27`; metal avg `-0.0238` n `21`; unknown avg `6.7912` n `1253`
- 1h: commodity avg `0.0186` n `13`; crypto_alt avg `-0.7262` n `240`; crypto_major avg `-0.6399` n `8`; equity avg `-1.258` n `169`; fx avg `-0.008` n `6`; index avg `-0.0946` n `27`; metal avg `-0.1111` n `21`; unknown avg `9.7215` n `1255`
- 4h: commodity avg `0.2328` n `13`; crypto_alt avg `-1.2897` n `240`; crypto_major avg `-2.4593` n `8`; equity avg `-0.713` n `169`; fx avg `0.0225` n `6`; index avg `-0.0713` n `27`; metal avg `-0.2487` n `21`; unknown avg `4.5446` n `1255`
- 24h: commodity avg `0.5524` n `13`; crypto_alt avg `-1.4162` n `240`; crypto_major avg `-2.9254` n `8`; equity avg `-0.5667` n `169`; fx avg `0.019` n `6`; index avg `-0.1212` n `27`; metal avg `-0.6261` n `21`; unknown avg `5.8219` n `1148`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1534`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1334`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0686`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.063`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0627`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0608`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0607`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.055`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0474`, n `668`, weak_sample_signal
