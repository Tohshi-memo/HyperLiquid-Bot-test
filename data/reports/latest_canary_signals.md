# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T18:37:58.150351+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0553` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_index_leads_crypto: score `1.0109` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0827` n `13`; crypto_alt avg `0.2472` n `240`; crypto_major avg `0.25` n `8`; equity avg `-0.1606` n `206`; fx avg `-0.0104` n `6`; index avg `-0.0194` n `27`; metal avg `-0.0183` n `21`; unknown avg `1.8152` n `1410`
- 1h: commodity avg `-0.192` n `13`; crypto_alt avg `-0.7546` n `240`; crypto_major avg `-1.039` n `8`; equity avg `-0.381` n `206`; fx avg `-0.0305` n `6`; index avg `-0.0281` n `27`; metal avg `-0.0648` n `21`; unknown avg `23.1743` n `1378`
- 4h: commodity avg `-0.3295` n `13`; crypto_alt avg `-0.8045` n `240`; crypto_major avg `-1.1762` n `8`; equity avg `-1.4938` n `206`; fx avg `-0.1432` n `6`; index avg `-0.1209` n `27`; metal avg `-0.3645` n `21`; unknown avg `18.1379` n `1356`
- 24h: commodity avg `-0.247` n `13`; crypto_alt avg `0.5544` n `240`; crypto_major avg `-1.5185` n `8`; equity avg `-0.6008` n `206`; fx avg `-0.1749` n `6`; index avg `-0.066` n `27`; metal avg `-0.1431` n `21`; unknown avg `3.5497` n `1132`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1348`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1334`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1333`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1157`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1038`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0996`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0858`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0832`, n `668`, weak_sample_signal
