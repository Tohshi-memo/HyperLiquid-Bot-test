# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T03:07:23.331440+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.8398` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0563` n `13`; crypto_alt avg `0.0864` n `240`; crypto_major avg `0.2415` n `8`; equity avg `-0.0146` n `170`; fx avg `0.0135` n `6`; index avg `0.0036` n `27`; metal avg `0.0691` n `21`; unknown avg `0.4212` n `1264`
- 1h: commodity avg `0.1875` n `13`; crypto_alt avg `0.6174` n `240`; crypto_major avg `0.1869` n `8`; equity avg `0.1183` n `170`; fx avg `-0.0085` n `6`; index avg `0.0053` n `27`; metal avg `0.0172` n `21`; unknown avg `-0.1686` n `1266`
- 4h: commodity avg `0.3089` n `13`; crypto_alt avg `1.8384` n `240`; crypto_major avg `2.0648` n `8`; equity avg `0.6527` n `170`; fx avg `-0.0523` n `6`; index avg `0.0219` n `27`; metal avg `0.225` n `21`; unknown avg `2.7246` n `1246`
- 24h: commodity avg `0.9921` n `13`; crypto_alt avg `0.685` n `240`; crypto_major avg `0.7621` n `8`; equity avg `3.7448` n `170`; fx avg `-0.1653` n `6`; index avg `0.2754` n `27`; metal avg `0.0847` n `21`; unknown avg `2.0811` n `1103`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1678`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0914`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0692`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.069`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0493`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0463`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0418`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0314`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0311`, n `668`, weak_sample_signal
