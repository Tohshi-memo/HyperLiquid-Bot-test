# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T21:37:33.757110+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.
- 1h_index_leads_crypto: score `1.0465` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0294` n `13`; crypto_alt avg `-0.1878` n `240`; crypto_major avg `-0.1574` n `8`; equity avg `0.1578` n `206`; fx avg `0.0152` n `6`; index avg `0.0204` n `27`; metal avg `-0.0166` n `21`; unknown avg `0.1483` n `1371`
- 1h: commodity avg `-0.0153` n `13`; crypto_alt avg `-0.6916` n `240`; crypto_major avg `-1.0262` n `8`; equity avg `0.0928` n `206`; fx avg `0.0123` n `6`; index avg `0.0203` n `27`; metal avg `-0.0833` n `21`; unknown avg `4.4454` n `1265`
- 4h: commodity avg `-0.0033` n `13`; crypto_alt avg `-0.706` n `240`; crypto_major avg `-0.5108` n `8`; equity avg `0.0907` n `206`; fx avg `0.0251` n `6`; index avg `0.0242` n `27`; metal avg `-0.0113` n `21`; unknown avg `2.8228` n `1217`
- 24h: commodity avg `-0.0742` n `13`; crypto_alt avg `-0.1072` n `240`; crypto_major avg `0.1388` n `8`; equity avg `0.3412` n `206`; fx avg `0.0021` n `6`; index avg `0.0433` n `27`; metal avg `0.0749` n `21`; unknown avg `167.092` n `1035`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.12`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1004`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0988`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0953`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0937`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0821`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0719`, n `668`, weak_sample_signal
