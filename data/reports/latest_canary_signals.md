# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T03:51:45.571929+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `2.0878` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_commodity_crypto_divergence: score `2.0441` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `0.0298` n `13`; crypto_alt avg `0.0685` n `240`; crypto_major avg `0.1106` n `8`; equity avg `-0.0522` n `206`; fx avg `-0.0015` n `6`; index avg `-0.0074` n `27`; metal avg `-0.1367` n `21`; unknown avg `0.2845` n `1509`
- 1h: commodity avg `0.0936` n `13`; crypto_alt avg `0.1207` n `240`; crypto_major avg `0.1332` n `8`; equity avg `-0.1344` n `206`; fx avg `-0.0325` n `6`; index avg `-0.0199` n `27`; metal avg `0.3346` n `21`; unknown avg `4.8124` n `1485`
- 4h: commodity avg `0.4657` n `13`; crypto_alt avg `1.9591` n `240`; crypto_major avg `2.5098` n `8`; equity avg `0.422` n `206`; fx avg `-0.0952` n `6`; index avg `0.0542` n `27`; metal avg `1.288` n `21`; unknown avg `4.7246` n `1421`
- 24h: commodity avg `0.0533` n `13`; crypto_alt avg `4.6121` n `240`; crypto_major avg `4.5407` n `8`; equity avg `-0.3258` n `206`; fx avg `-0.1984` n `6`; index avg `-0.1142` n `27`; metal avg `1.047` n `21`; unknown avg `2.4415` n `1102`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.175`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1675`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1384`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.133`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1159`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.109`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1087`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1066`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1053`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1021`, n `668`, weak_sample_signal
