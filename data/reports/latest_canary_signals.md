# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T14:52:28.948556+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_crypto_metal_divergence: score `-1.6599` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.447` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0123` n `13`; crypto_alt avg `-0.14` n `240`; crypto_major avg `-0.1649` n `8`; equity avg `-0.1451` n `169`; fx avg `-0.0105` n `6`; index avg `-0.0303` n `27`; metal avg `0.0109` n `21`; unknown avg `4.304` n `1267`
- 1h: commodity avg `-0.004` n `13`; crypto_alt avg `-1.079` n `240`; crypto_major avg `-1.5131` n `8`; equity avg `-1.0732` n `169`; fx avg `0.0039` n `6`; index avg `-0.0661` n `27`; metal avg `0.1468` n `21`; unknown avg `40.0509` n `1255`
- 4h: commodity avg `-0.1891` n `13`; crypto_alt avg `-0.5687` n `240`; crypto_major avg `-0.2065` n `8`; equity avg `-0.2099` n `169`; fx avg `0.0315` n `6`; index avg `0.0115` n `27`; metal avg `0.8198` n `21`; unknown avg `0.8719` n `1229`
- 24h: commodity avg `-0.6393` n `13`; crypto_alt avg `-2.891` n `240`; crypto_major avg `-1.8677` n `8`; equity avg `-1.846` n `169`; fx avg `0.0063` n `6`; index avg `-0.251` n `27`; metal avg `-0.202` n `21`; unknown avg `159.2901` n `1097`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1129`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0944`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0906`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0879`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.078`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0779`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
